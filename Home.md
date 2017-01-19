cloudJHub

An implementation of JupyterHub within the Amazon cloud (AWS), with automatic scaling up and down.

# Overview

This system launches online Jupyter notebook coding environments for users. Users can log in without any setup and start using Jupyter Notebook. Users each get an EC2 instance that is created when the user first logs in. The instance is stopped when the user is deemed inactive (to save on hosting costs) and started again when the user logs back in.

# Deploying The System
