# Manuals to read

Linux Namespace 
cgroups
inode
overlayfs


### what are containers?
Containers is a loose construct made by utilizing Linux namespaces and control groups or cgroups.


## Storage Drivers
Docker uses storage drivers to store image layers, and to store data in the writable layer of a container.  
Container's writable layer doesn't persist after the container is deleted.  
Each layer except the very last one is read-only.


`docker ps -s` size and virtual size of running container

`size` amount of data (on disk) that's used for the writable layer of each container
`virtual size`: the amount of data used for the read-only image data used by the container plus the container's writable layer size.

## Copy On Write Strategy
strategy of sharing and copying files for maximum efficiency.
1. If a file or directory exists in a lower layer within the image, and another
layer (including the writable layer) needs read access to it, it just uses the existing file. 
2. The first time another layer needs to modify the file (when building the image or running the container),
the file is copied into that layer and modified


### OCI Image Format Specification
### OCI Runtime Specification
## OCI Distribution Specification

### Pulling manifest and Blob

`GET /v2/<name>/manifests/<reference>`

<name> refers to the namespace of the repository
<reference> MUST be either (a) the digest of the manifest or (b) a tag.

`200 ok`
The Docker-Content-Digest header, if present on the response, returns the canonical digest of the uploaded blob which MAY differ from the provided digest.

`GET /v2/<name>/blobs/<digest>`



later :

Pushing Manifests with Subject

Listing Referrers
