# Excerpt
This is the syscall in charge of the closing of semaphores.
# Signature
`int disastrOS_closeSemaphore(int sem_id)`
# Description
This function retrieves the `fd` of the `sem` to close and than the `SemDescriptorList` with function `SemDescriptorList_byFd`. In case the `sem` is not in the process, the function returns an error. Otherwise removes the descriptor from the process list with function `List_detach`. 
Than the function takes the `sem`  from the `semDescriptor` and removes the descriptor pointer from the resource list.
In case the number of remaining descriptors of the `sem` is 0, then the function removes the `sem` and finally free memory.
### Assigned to
[@RiccardoBianchini](https://github.com/RiccardoBianchini)