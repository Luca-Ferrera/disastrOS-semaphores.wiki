# Excerpt
This is the syscall in charge of the closing of semaphores.
# Signature
`int disastrOS_closeSemaphore(int sem_id)`
# Description
This function retrieves the `fd` of the `sem` to close and than the `SemDescriptorList` with function `SemDescriptorList_byFd`. In case the `sem` is not in the process, the function returns an error. Otherwise removes the descriptor from the process list with function `List_detach`. 
### Assigned to
[@RiccardoBianchini](https://github.com/RiccardoBianchini)