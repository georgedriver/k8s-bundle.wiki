This guide provides step-by-step instructions to show you how to install k8s-bundle in Microk8s on Ubuntu 18.04.

- [Prerequisites](#prerequisites)
- [Install k8s-bundle](#install-k8s-bundle)
  * [Step 1: Enabling dashboard dns ingress storage in Microk8s](#step-1-enabling-dashboard-dns-ingress-storage-in-microk8s)
  * [Step 2: Prepare environments gotmpl file](#step-2-prepare-environments-gotmpl-file)
  * [Step 3: Prepare env file](#step-3-prepare-env-file)
  * [Step 4: Prepare the kubeconfig file](#step-4-prepare-the-kubeconfig-file)
  * [Step 5: Install k8s-bundle](#step-5-install-k8s-bundle)
- [How To Uninstall k8s-bundle](#how-to-uninstall-k8s-bundle)

# Prerequisites

Before you get started, make sure you have the following ready:

* Ubuntu 18.04 OS with minimal 6 CPU, 16 GB RAM.
* Microk8s installed on the OS with (tested) version 1.18/stable.
* This guide is intended for a fresh installation, at the very least you should ensure you can access the Microk8s with the kubeconfig file, k8s-bundle will automatically link this kubeconfig file and deploy helm into that cluster. 
* A domain managed by Alicloud.
* access/secret key from alicloud to control the DNS services https://dns.console.aliyun.com.
* Github [token](https://github.com/settings/tokens) created with read repo permission.
* Docker client running on your local computer.
* DO NOT INSTALL K8S-BUNDLE UNTIL YOUR KNOW EXACTLY WHAT'S CLUSTER IT WILL BE DEPLOYED.

# Install k8s-bundle

## Step 1: Enabling dashboard dns ingress storage in Microk8s

Enabling dashboard dns ingress storage in Microk8s with below commands:

```shell
# install add-ons
/snap/bin/microk8s enable dashboard dns ingress storage

# show the installed add-ons
/snap/bin/microk8s.status
```

## Step 2: Prepare environments gotmpl file
Copy the example gotmpl into the same [environments directory](https://github.com/georgedriver/k8s-bundle/blob/master/environments/dev.yaml.gotmpl), and choose which components need to be installed, save it to the same directory, let's say you use the name `dev.yaml.gotmpl` for the file.

## Step 3: Prepare env file
Copy file `.env.example` to the `env` file, make sure all the environment has been replaced with your own values.

## Step 4: Prepare the kubeconfig file
Copy the output of `/snap/bin/microk8s.config` in Ubuntu OS and copy it to your local computer to the file `~/.kube/config`.

## Step 5: Install k8s-bundle

```
# lint
ENV=<environment name> make lint

# diff
ENV=<environment name> make diff

# sync
ENV=<environment name> make sync
```

# How To Uninstall k8s-bundle
