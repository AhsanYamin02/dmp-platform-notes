# Architecture Overview

## System Flow
Local Linux workstation -> Git/GitHub -> Terraform -> AWS infrastructure -> Ansible configuration -> Docker image build -> Kubernetes deployment -> CI/CD automation -> Monitoring and troubleshooting

## Core Idea
The project is designed as a layered engineering system in which each tool has a specific operational role and all changes are documented and reproducible.

## Initial Deployment Objective
Deploy a simple Python application through a full path from infrastructure creation to Kubernetes operation.
