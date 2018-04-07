# Excerpt
This is the syscall in charge of the waiting operation on semaphores

# Signature
`int disastrOS_waitSemaphore(int sem_fd)`

# Description
This function brings the `SemDescriptorFd` as input parameter.
It searches in the `SemDescriptorList` for the `sem_desc` using `sem_fd`, then brings the `Semaphore` linked to that descriptor.
The implementation of waitSemaphore function is the following:
- Decrement by 1 the semaphore's value
- Check if the current value is negative
- If not move on and return 0
- Else it'll put the running process in the `waitingList` and in the semaphore's `waitingList`

#### Assigned to 
[@Luca-Ferrera](https://github.com/Luca-Ferrera)