# Excerpt
This is the syscall in charge of the __signal__ operation on semaphores

# Signature
`int disastrOS_postSemaphore(int sem_fd)`

# Description
This function takes the `SemDescriptorFd` as input parameter.
It searches the `SemDescriptorList` for the `sem_desc` using `sem_fd`, then retrieves the `Semaphore` linked to that descriptor.
The implementation of postSemaphore function is the following:
- Increment by 1 the semaphore's value
- Check if the current value is negative or equal to 0
- If not move on and return 0
- Else it'll retrieve the next process that is waiting on that semaphore, remove it from he waiting list and add it to the ready list.
#### Assigned to 
[@Daniele Paliotta](https://github.com/dpstart)