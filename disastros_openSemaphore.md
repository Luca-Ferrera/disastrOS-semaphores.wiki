# Excerpt
This is the syscall in charge of the opening and the creation of semaphores

# Signature
`int disastros_openSemaphore(int semaphore_id, int oflag);`  
`int disastros_openSemaphore(int semaphore_id, int oflag, int count);`

# Description
Depending on the flags specified in the `oflag` variable the `disastros_openSemaphore` acts differently:
- `oflag = DSOS_CREATE` => A new semaphore with the `semaphore_id` **id** and an initial **count** equal to `count` is created. If a semaphore with the same id already exists `DSOS_ESEMAPHORECREATE` error is returned
- `oflag = DSOS_EXCL` => It is checked if the process requesting the opening of the semaphore is the only one owning it, otherwise `DSOS_ESEMAPHORENOEXCL` is returned

Once the semaphore is retrieved a `SemDescriptor` owned by the requesting process is linked to it.
A `SemDescriptorPointer` pointing to the process is then inserted in the semaphore's list of all the process owning it  

## Notes
If `count` is specified but `DSOS_CREATE` is not, it will totally be ignored