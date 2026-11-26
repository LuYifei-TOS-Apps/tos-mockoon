# Mockoon on TOS privacy policy

The NAS administrator operates the mock API and manages its definitions, network access, logs and backups.

## Processing and storage

Mockoon reads API definitions and response examples from the Docker volume mounted at `/home/mockoon`. It processes client requests to select and return configured mock responses. Standard logs may record request paths and HTTP statuses. The package disables file logging and the administrative API. Use synthetic sample data in your definitions and requests.

## Sharing and external services

The package binds the mock API to NAS loopback. Clients receive the responses in the definitions and any configured proxy behavior can forward requests to an upstream. Installation and updates can contact the TOS platform, GitHub Releases and Docker Hub for downloads.

## Retention and data requests

The NAS administrator manages data in the definitions, Docker logs, retained test outputs and backups. Remove or edit the relevant files and restart the service to remove sample data. Verify the TOS data options before deleting the Docker volume. Use this repository's issue tracker for packaging issues and exclude private API definitions and unredacted logs.
