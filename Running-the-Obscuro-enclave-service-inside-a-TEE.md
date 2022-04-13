Obscuro uses [EGo](https://www.ego.dev/) to run the Obscuro enclave service inside SGX. EGo supports running the enclave in simulation mode using the `OE_SIMULATION=1` environment variable.

This page provides information on running the enclave service outside of simulation mode.

## Creating an SGX VM in Azure

You can create an SGX VM in Azure using the ARM template below. You can create a custom deployment based on a template [here](https://portal.azure.com/#create/Microsoft.Template).

You can then connect to the machine via SSH using the `obscuro` user (e.g. `ssh obscuro@XX.XX.XXX.XXX`).

Once connected, run the setup script below to set up and start the enclave service.

The SGX VM exposes the enclave service on port 11000.

### Azure SGX VM setup script

This is a script for setting up and starting the enclave service on an SGX-enabled Azure VM.

The `$1` variable must be updated to be an integer representing the 20 bytes of the node's address. If running the script from a file, just pass this integer as the first argument (e.g. `sh setup.sh 3`).

	sudo apt-get update
	sudo apt-get install -y docker.io
	sudo systemctl enable --now docker
	
	git clone https://github.com/obscuronet/obscuro-playground
	sudo docker build -t obscuro_enclave - < obscuro-playground/dockerfiles/enclave.Dockerfile
	
	sudo docker run -e OE_SIMULATION=0 --privileged -v /dev/sgx:/dev/sgx -p 11000:11000/tcp obscuro_enclave --nodeID $1 --address :11000
	
### Azure SGX VM ARM template

This is an ARM template for an SGX-enabled Azure VM. This template was created based on a manual deployment created via the Azure Portal, with the following changes:

* `storageProfile.osDisk.managedDisk.storageAccountType` was changed to `Standard_LRS` (rather than pointing to an existing disk)
* `osProfile.requireGuestProvisionSignal` was removed
* An `osProfile.adminPassword` entry was added, with a dummy value

Before deploying, the template must be updated to specify the admin password under `osProfile.adminPassword`, and the email address under `notificationSettings.emailRecipient`. The password must meet the requirements set out [here](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/faq#what-are-the-password-requirements-when-creating-a-vm-).
	
	{
    "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
    "contentVersion": "1.0.0.0",
    "parameters": {
        "virtualMachines_enclave_service_sgx_name": {
            "defaultValue": "enclave-service-sgx",
            "type": "String"
        },
        "virtualNetworks_EnclaveServiceSGX_vnet_name": {
            "defaultValue": "EnclaveServiceSGX-vnet",
            "type": "String"
        },
        "publicIPAddresses_enclave_service_sgx_ip_name": {
            "defaultValue": "enclave-service-sgx-ip",
            "type": "String"
        },
        "networkInterfaces_enclave_service_s168_z1_name": {
            "defaultValue": "enclave-service-s168_z1",
            "type": "String"
        },
        "networkSecurityGroups_enclave_service_sgx_nsg_name": {
            "defaultValue": "enclave-service-sgx-nsg",
            "type": "String"
        },
        "schedules_shutdown_computevm_enclave_service_sgx_name": {
            "defaultValue": "shutdown-computevm-enclave-service-sgx",
            "type": "String"
        }
    },
    "variables": {},
    "resources": [
        {
            "type": "Microsoft.Network/networkSecurityGroups",
            "apiVersion": "2020-11-01",
            "name": "[parameters('networkSecurityGroups_enclave_service_sgx_nsg_name')]",
            "location": "uksouth",
            "properties": {
                "securityRules": [
                    {
                        "name": "SSH",
                        "properties": {
                            "protocol": "TCP",
                            "sourcePortRange": "*",
                            "destinationPortRange": "22",
                            "sourceAddressPrefix": "*",
                            "destinationAddressPrefix": "*",
                            "access": "Allow",
                            "priority": 300,
                            "direction": "Inbound",
                            "sourcePortRanges": [],
                            "destinationPortRanges": [],
                            "sourceAddressPrefixes": [],
                            "destinationAddressPrefixes": []
                        }
                    },
                    {
                        "name": "HTTP",
                        "properties": {
                            "protocol": "TCP",
                            "sourcePortRange": "*",
                            "destinationPortRange": "80",
                            "sourceAddressPrefix": "*",
                            "destinationAddressPrefix": "*",
                            "access": "Allow",
                            "priority": 320,
                            "direction": "Inbound",
                            "sourcePortRanges": [],
                            "destinationPortRanges": [],
                            "sourceAddressPrefixes": [],
                            "destinationAddressPrefixes": []
                        }
                    },
                    {
                        "name": "EnclaveService",
                        "properties": {
                            "protocol": "TCP",
                            "sourcePortRange": "*",
                            "destinationPortRange": "11000",
                            "sourceAddressPrefix": "*",
                            "destinationAddressPrefix": "*",
                            "access": "Allow",
                            "priority": 340,
                            "direction": "Inbound",
                            "sourcePortRanges": [],
                            "destinationPortRanges": [],
                            "sourceAddressPrefixes": [],
                            "destinationAddressPrefixes": []
                        }
                    }
                ]
            }
        },
        {
            "type": "Microsoft.Network/publicIPAddresses",
            "apiVersion": "2020-11-01",
            "name": "[parameters('publicIPAddresses_enclave_service_sgx_ip_name')]",
            "location": "uksouth",
            "sku": {
                "name": "Standard",
                "tier": "Regional"
            },
            "zones": [
                "1"
            ],
            "properties": {
                "ipAddress": "20.68.161.23",
                "publicIPAddressVersion": "IPv4",
                "publicIPAllocationMethod": "Static",
                "idleTimeoutInMinutes": 4,
                "ipTags": []
            }
        },
        {
            "type": "Microsoft.Network/virtualNetworks",
            "apiVersion": "2020-11-01",
            "name": "[parameters('virtualNetworks_EnclaveServiceSGX_vnet_name')]",
            "location": "uksouth",
            "properties": {
                "addressSpace": {
                    "addressPrefixes": [
                        "10.0.0.0/16"
                    ]
                },
                "subnets": [
                    {
                        "name": "default",
                        "properties": {
                            "addressPrefix": "10.0.0.0/24",
                            "delegations": [],
                            "privateEndpointNetworkPolicies": "Enabled",
                            "privateLinkServiceNetworkPolicies": "Enabled"
                        }
                    }
                ],
                "virtualNetworkPeerings": [],
                "enableDdosProtection": false
            }
        },
        {
            "type": "Microsoft.Compute/virtualMachines",
            "apiVersion": "2021-11-01",
            "name": "[parameters('virtualMachines_enclave_service_sgx_name')]",
            "location": "uksouth",
            "dependsOn": [
                "[resourceId('Microsoft.Network/networkInterfaces', parameters('networkInterfaces_enclave_service_s168_z1_name'))]"
            ],
            "zones": [
                "1"
            ],
            "properties": {
                "hardwareProfile": {
                    "vmSize": "Standard_DC2s_v2"
                },
                "storageProfile": {
                    "imageReference": {
                        "publisher": "canonical",
                        "offer": "0001-com-ubuntu-server-focal",
                        "sku": "20_04-lts-gen2",
                        "version": "latest"
                    },
                    "osDisk": {
                        "osType": "Linux",
                        "name": "[concat(parameters('virtualMachines_enclave_service_sgx_name'), '_OsDisk_1_8418cca526b242a9a18a2eea7a0fce04')]",
                        "createOption": "FromImage",
                        "caching": "ReadWrite",
                        "managedDisk": {
                            "storageAccountType": "Standard_LRS"
                        },
                        "deleteOption": "Delete"
                    },
                    "dataDisks": []
                },
                "osProfile": {
                    "computerName": "[parameters('virtualMachines_enclave_service_sgx_name')]",
                    "adminUsername": "obscuro",
                    "adminPassword": "",
                    "linuxConfiguration": {
                        "disablePasswordAuthentication": false,
                        "provisionVMAgent": true,
                        "patchSettings": {
                            "patchMode": "ImageDefault",
                            "assessmentMode": "ImageDefault"
                        }
                    },
                    "secrets": [],
                    "allowExtensionOperations": true
                },
                "networkProfile": {
                    "networkInterfaces": [
                        {
                            "id": "[resourceId('Microsoft.Network/networkInterfaces', parameters('networkInterfaces_enclave_service_s168_z1_name'))]",
                            "properties": {
                                "deleteOption": "Detach"
                            }
                        }
                    ]
                },
                "diagnosticsProfile": {
                    "bootDiagnostics": {
                        "enabled": true
                    }
                }
            }
        },
        {
            "type": "microsoft.devtestlab/schedules",
            "apiVersion": "2018-09-15",
            "name": "[parameters('schedules_shutdown_computevm_enclave_service_sgx_name')]",
            "location": "uksouth",
            "dependsOn": [
                "[resourceId('Microsoft.Compute/virtualMachines', parameters('virtualMachines_enclave_service_sgx_name'))]"
            ],
            "properties": {
                "status": "Enabled",
                "taskType": "ComputeVmShutdownTask",
                "dailyRecurrence": {
                    "time": "2200"
                },
                "timeZoneId": "GMT Standard Time",
                "notificationSettings": {
                    "status": "Enabled",
                    "timeInMinutes": 30,
                    "emailRecipient": "replace@me",
                    "notificationLocale": "en"
                },
                "targetResourceId": "[resourceId('Microsoft.Compute/virtualMachines', parameters('virtualMachines_enclave_service_sgx_name'))]"
            }
        },
        {
            "type": "Microsoft.Network/networkSecurityGroups/securityRules",
            "apiVersion": "2020-11-01",
            "name": "[concat(parameters('networkSecurityGroups_enclave_service_sgx_nsg_name'), '/HTTP')]",
            "dependsOn": [
                "[resourceId('Microsoft.Network/networkSecurityGroups', parameters('networkSecurityGroups_enclave_service_sgx_nsg_name'))]"
            ],
            "properties": {
                "protocol": "TCP",
                "sourcePortRange": "*",
                "destinationPortRange": "80",
                "sourceAddressPrefix": "*",
                "destinationAddressPrefix": "*",
                "access": "Allow",
                "priority": 320,
                "direction": "Inbound",
                "sourcePortRanges": [],
                "destinationPortRanges": [],
                "sourceAddressPrefixes": [],
                "destinationAddressPrefixes": []
            }
        },
        {
            "type": "Microsoft.Network/networkSecurityGroups/securityRules",
            "apiVersion": "2020-11-01",
            "name": "[concat(parameters('networkSecurityGroups_enclave_service_sgx_nsg_name'), '/SSH')]",
            "dependsOn": [
                "[resourceId('Microsoft.Network/networkSecurityGroups', parameters('networkSecurityGroups_enclave_service_sgx_nsg_name'))]"
            ],
            "properties": {
                "protocol": "TCP",
                "sourcePortRange": "*",
                "destinationPortRange": "22",
                "sourceAddressPrefix": "*",
                "destinationAddressPrefix": "*",
                "access": "Allow",
                "priority": 300,
                "direction": "Inbound",
                "sourcePortRanges": [],
                "destinationPortRanges": [],
                "sourceAddressPrefixes": [],
                "destinationAddressPrefixes": []
            }
        },
        {
            "type": "Microsoft.Network/networkSecurityGroups/securityRules",
            "apiVersion": "2020-11-01",
            "name": "[concat(parameters('networkSecurityGroups_enclave_service_sgx_nsg_name'), '/EnclaveService')]",
            "dependsOn": [
                "[resourceId('Microsoft.Network/networkSecurityGroups', parameters('networkSecurityGroups_enclave_service_sgx_nsg_name'))]"
            ],
            "properties": {
                "protocol": "TCP",
                "sourcePortRange": "*",
                "destinationPortRange": "11000",
                "sourceAddressPrefix": "*",
                "destinationAddressPrefix": "*",
                "access": "Allow",
                "priority": 340,
                "direction": "Inbound",
                "sourcePortRanges": [],
                "destinationPortRanges": [],
                "sourceAddressPrefixes": [],
                "destinationAddressPrefixes": []
            }
        },
        {
            "type": "Microsoft.Network/virtualNetworks/subnets",
            "apiVersion": "2020-11-01",
            "name": "[concat(parameters('virtualNetworks_EnclaveServiceSGX_vnet_name'), '/default')]",
            "dependsOn": [
                "[resourceId('Microsoft.Network/virtualNetworks', parameters('virtualNetworks_EnclaveServiceSGX_vnet_name'))]"
            ],
            "properties": {
                "addressPrefix": "10.0.0.0/24",
                "delegations": [],
                "privateEndpointNetworkPolicies": "Enabled",
                "privateLinkServiceNetworkPolicies": "Enabled"
            }
        },
        {
            "type": "Microsoft.Network/networkInterfaces",
            "apiVersion": "2020-11-01",
            "name": "[parameters('networkInterfaces_enclave_service_s168_z1_name')]",
            "location": "uksouth",
            "dependsOn": [
                "[resourceId('Microsoft.Network/publicIPAddresses', parameters('publicIPAddresses_enclave_service_sgx_ip_name'))]",
                "[resourceId('Microsoft.Network/virtualNetworks/subnets', parameters('virtualNetworks_EnclaveServiceSGX_vnet_name'), 'default')]",
                "[resourceId('Microsoft.Network/networkSecurityGroups', parameters('networkSecurityGroups_enclave_service_sgx_nsg_name'))]"
            ],
            "properties": {
                "ipConfigurations": [
                    {
                        "name": "ipconfig1",
                        "properties": {
                            "privateIPAddress": "10.0.0.4",
                            "privateIPAllocationMethod": "Dynamic",
                            "publicIPAddress": {
                                "id": "[resourceId('Microsoft.Network/publicIPAddresses', parameters('publicIPAddresses_enclave_service_sgx_ip_name'))]"
                            },
                            "subnet": {
                                "id": "[resourceId('Microsoft.Network/virtualNetworks/subnets', parameters('virtualNetworks_EnclaveServiceSGX_vnet_name'), 'default')]"
                            },
                            "primary": true,
                            "privateIPAddressVersion": "IPv4"
                        }
                    }
                ],
                "dnsSettings": {
                    "dnsServers": []
                },
                "enableAcceleratedNetworking": true,
                "enableIPForwarding": false,
                "networkSecurityGroup": {
                    "id": "[resourceId('Microsoft.Network/networkSecurityGroups', parameters('networkSecurityGroups_enclave_service_sgx_nsg_name'))]"
                }
            }
        }
    ]
	}

## Processors that support SGX

The official list of servers supporting SGX can be found [here](https://ark.intel.com/content/www/us/en/ark/search/featurefilter.html?productType=873&2_SoftwareGuardExtensions=Yes%20with%20both%20Intel%C2%AE%20SPS%20and%20Intel%C2%AE%20ME).

## Cloud providers that support SGX

Intel provides its own list of cloud service providers for SGX [here](https://www.intel.sg/content/www/xa/en/architecture-and-technology/sgx-product-offerings.html).

We found that:

* Azure, Alibaba Cloud and G-Core Labs provide SGX-enabled virtual machines
* OVH, IBM and G-Core Labs provide SGX-compatible bare-metal machines

### Azure

Azure provides SGX-enabled VMs in its [DCsv2](https://docs.microsoft.com/en-us/azure/virtual-machines/dcv2-series) and [DCsv3 and DCdsv3](https://docs.microsoft.com/en-us/azure/virtual-machines/dcv3-series) series.

The most powerful of these machines (`Standard_DC48ds_v3`) has 256 GB of EPC memory.

The official guide for SGX VMs on Azure is [here](https://docs.microsoft.com/en-us/azure/confidential-computing/virtual-machine-solutions-sgx). Quickstart guides are available for creating SGX VMs via the [Azure portal](https://docs.microsoft.com/en-us/azure/confidential-computing/quick-create-portal) and the [Azure Marketplace](https://docs.microsoft.com/en-us/azure/confidential-computing/quick-create-marketplace).

### Alibaba Cloud

Alibaba Cloud provides SGX-enabled VMs in its [g7t, c7t, and r7t](https://www.alibabacloud.com/help/en/elastic-compute-service/latest/security-enhanced-instance-family-overview) families.

The most powerful machine in the c7t family (`ecs.c7t.32xlarge`) has 128 GiB of encrypted memory.

An overview of the c7t family is [here](ecs.c7t.32xlarge). A guide to building an SGX-enabled instance is [here](https://www.alibabacloud.com/help/en/elastic-compute-service/latest/build-an-sgx-encrypted-computing-environment).

### OVH

OVH supports SGX on their Advance dedicated servers running Intel Xeon E. See the guide to running an SGX-enabled server [here](https://docs.ovh.com/gb/en/dedicated/enable-and-use-intel-sgx/).

### IBM

IBM allows you to provision bare-metal SGX servers (Intel Xeon E-2174G). See [here](https://cloud.ibm.com/docs/bare-metal?topic=bare-metal-bm-server-provision-sgx).

### G-Core Labs

G-Core Labs allows for the provisioning of [bare-metal](https://gcorelabs.com/cloud/bare-metal-servers/) and [virtual](https://gcorelabs.com/cloud/compute-resources/) SGX-enabled machines (select `SGX` under `Type of VM`).