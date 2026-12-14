# ⌨️ Azure CLI Commands – Quick Reference

![Azure CLI](https://img.shields.io/badge/Azure%20CLI-0078D4?logo=microsoftazure&logoColor=white)

A handy reference of commonly used **Azure CLI** commands, with links to the official Microsoft documentation.

## 📄 What's inside
| File | Description |
|---|---|
| `Azure CLI commands.pdf` | Command reference sheet |

## ⚡ A few everyday commands
```bash
az login                                   # sign in
az account list -o table                   # list subscriptions
az account set --subscription "<name-or-id>"
az group create -n my-rg -l eastus         # create a resource group
az resource list -g my-rg -o table         # list resources in a group
az group delete -n my-rg --yes --no-wait   # delete a resource group
```

📖 Full reference: [Azure CLI documentation](https://learn.microsoft.com/cli/azure/)

## 👤 Author
**Akshay Tondak** – Microsoft Certified Trainer · [LinkedIn](https://www.linkedin.com/in/akshay-tondak)
