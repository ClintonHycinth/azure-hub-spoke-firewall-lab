# Azure Hub-and-Spoke Networking Lab with Azure Firewall and UDRs

## Overview

This project demonstrates the design and implementation of a secure and scalable hub-and-spoke network architecture in Microsoft Azure. The lab includes a Hub-VNet, a Spoke-VNet, VNet peering, Azure Firewall in the hub, and a User Defined Route (UDR) in the spoke subnet to force outbound traffic through the firewall.

## Objectives

- Build a hub-and-spoke network topology in Azure
- Configure private connectivity using VNet peering
- Deploy Azure Firewall in the hub network
- Route spoke outbound traffic through the firewall using a UDR
- Validate connectivity and traffic flow between hub and spoke resources

## Architecture Components

- Resource Group
- Hub-VNet
- Spoke-VNet
- Hub-Subnet
- Spoke-Subnet
- AzureFirewallSubnet
- Azure Firewall
- VNet Peering
- Route Table
- Virtual Machines

## Architecture Diagram

<img width="615" height="395" alt="image" src="https://github.com/user-attachments/assets/f1b64cfa-562c-4359-869c-5f170ddc3819" />


## Implementation Summary

1. Created the Hub-VNet and Spoke-VNet
2. Created subnets for workloads and Azure Firewall
3. Deployed virtual machines in both networks
4. Configured VNet peering between hub and spoke
5. Deployed Azure Firewall in the hub
6. Created and associated a route table to the spoke subnet
7. Added a default route (0.0.0.0/0) pointing to the Azure Firewall private IP
8. Tested connectivity and validated routing behavior

## Key Learning Outcomes

- Understanding hub-and-spoke design in Azure
- Centralising network security with Azure Firewall
- Using UDRs to control traffic paths
- Improving scalability and governance in cloud network design

## Tools and Services Used

- Microsoft Azure Portal
- Azure Virtual Network
- Azure Firewall
- Route Tables
- Virtual Machines
- VNet Peering
