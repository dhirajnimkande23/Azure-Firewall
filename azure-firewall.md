Here’s a **professional, ready-to-use README.md** for your GitHub repo 🚀

---

```md
# 🚀 Azure Firewall Hub-Spoke Architecture Lab

## 📌 Overview
This project demonstrates a real-world implementation of a **Hub-Spoke network architecture** using Azure Firewall to secure and control traffic between Azure resources.

The setup ensures centralized security, controlled internet access, and secure communication between workloads.

---

## 🏗️ Architecture

```

```
            Internet 🌐
                │
                ▼
      Azure Firewall (Hub VNet)
                │
    ┌───────────┼───────────┐
    ▼                       ▼
```

Spoke VNet              Spoke VNet
(Application)           (Future DB)
│
▼
Virtual Machine

````

---

## 🔧 Tech Stack

- Microsoft Azure
- Azure Firewall
- Virtual Network (VNet)
- Subnets
- Route Tables (UDR)
- Network Security Groups (NSG)
- Azure Virtual Machines
- Azure CLI

---

## 🎯 Objectives

- Implement Hub-Spoke architecture
- Deploy Azure Firewall in Hub VNet
- Route all traffic via Firewall using UDR
- Control inbound and outbound traffic
- Secure workloads in Spoke VNet

---

## 🚀 Implementation Steps

### 1️⃣ Create Resource Group
```bash
az group create --name fw-rg --location centralindia
````

---

### 2️⃣ Create Hub VNet (Firewall)

```bash
az network vnet create \
  --resource-group fw-rg \
  --name hub-vnet \
  --address-prefix 10.0.0.0/16 \
  --subnet-name AzureFirewallSubnet \
  --subnet-prefix 10.0.1.0/24
```

---

### 3️⃣ Create Spoke VNet

```bash
az network vnet create \
  --resource-group fw-rg \
  --name spoke-vnet \
  --address-prefix 10.1.0.0/16 \
  --subnet-name app-subnet \
  --subnet-prefix 10.1.1.0/24
```

---

### 4️⃣ Configure VNet Peering

```bash
az network vnet peering create \
  --name hub-to-spoke \
  --resource-group fw-rg \
  --vnet-name hub-vnet \
  --remote-vnet spoke-vnet \
  --allow-vnet-access
```

```bash
az network vnet peering create \
  --name spoke-to-hub \
  --resource-group fw-rg \
  --vnet-name spoke-vnet \
  --remote-vnet hub-vnet \
  --allow-vnet-access
```

---

### 5️⃣ Create Public IP

```bash
az network public-ip create \
  --resource-group fw-rg \
  --name fw-pip \
  --sku Standard
```

---

### 6️⃣ Deploy Azure Firewall

```bash
az network firewall create \
  --name myFirewall \
  --resource-group fw-rg \
  --location centralindia
```

---

### 7️⃣ Configure Firewall IP

```bash
az network firewall ip-config create \
  --firewall-name myFirewall \
  --resource-group fw-rg \
  --name fw-config \
  --public-ip-address fw-pip \
  --vnet-name hub-vnet
```

---

### 8️⃣ Create Route Table (UDR)

```bash
az network route-table create \
  --resource-group fw-rg \
  --name fw-udr
```

---

### 9️⃣ Add Route to Firewall

```bash
az network route-table route create \
  --resource-group fw-rg \
  --route-table-name fw-udr \
  --name route-to-fw \
  --address-prefix 0.0.0.0/0 \
  --next-hop-type VirtualAppliance \
  --next-hop-ip-address <FIREWALL_PRIVATE_IP>
```

---

### 🔟 Associate Route Table

```bash
az network vnet subnet update \
  --resource-group fw-rg \
  --vnet-name spoke-vnet \
  --name app-subnet \
  --route-table fw-udr
```

---

### 1️⃣1️⃣ Create Virtual Machine

```bash
az vm create \
  --resource-group fw-rg \
  --name myVM \
  --image Ubuntu2204 \
  --vnet-name spoke-vnet \
  --subnet app-subnet \
  --admin-username azureuser \
  --generate-ssh-keys
```

---

### 1️⃣2️⃣ Configure Firewall Rule

```bash
az network firewall network-rule create \
  --resource-group fw-rg \
  --firewall-name myFirewall \
  --collection-name allow-internet \
  --name allow-http \
  --protocols TCP \
  --source-addresses "*" \
  --destination-addresses "*" \
  --destination-ports 80 443 \
  --action Allow \
  --priority 100
```

---

## 🧪 Testing

SSH into VM and test internet access:

```bash
curl google.com
```

---

## 🔐 Security Features

* Centralized traffic control via Azure Firewall
* Outbound traffic filtering using UDR
* Network isolation using VNets and subnets
* Layer 3–7 traffic inspection

---

## 📊 Key Learnings

* Hub-Spoke architecture design
* Azure Firewall configuration
* Traffic routing using UDR
* Network security implementation in Azure

---

## 🔥 Future Enhancements

* Add Azure Application Gateway (WAF)
* Implement Private Endpoints
* Enable Azure Monitor & Log Analytics
* Integrate Azure Kubernetes Service (AKS)

---

## 🧠 Interview Explanation

“In this project, I implemented a hub-spoke architecture where Azure Firewall was deployed in the hub VNet. All traffic from the spoke VNet was routed through the firewall using UDR, and firewall rules were configured to control internet access and secure communication.”

---

## 👨‍💻 Author

Your Name
Dhiraj Nimkande
Azure | DevOps Engineer


```
