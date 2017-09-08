# This is a page for host specifics that you are trying to dump from
## Fedora
### Kernel Headers
`sudo yum install "kernel-devel-uname-r == $(uname -r)"`
`sudo yum install "kernel-headers-uname-r == $(uname -r)"`