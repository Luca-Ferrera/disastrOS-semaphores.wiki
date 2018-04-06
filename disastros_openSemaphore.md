### Excerpt
This is the syscall in charge of the opening and the creation of semaphores

### Signature
`int disastros_openSemaphore(int semaphore_id, int oflag);`  
`int disastros_openSemaphore(int semaphore_id, int oflag, int count);`

### Description
Depending on the flags specified in the `oflag` variable the `disastros_openSemaphore` acts differently:
- `oflag = DSOS_CREATE` -> A new semaphore with a `semaphore_id` **id** and an initial **count** equal to `count` is created. If a semaphore with the same id already exists `DSOS_ESEMAPHORECREATE` error is returned
- `oflag = DSOS_EXCL` -> It is checked whether the process requesting the opening of the semaphore is the only one owning it, otherwise `DSOS_ESEMAPHORENOEXCL` is returned

Once the semaphore is retrieved a `SemDescriptor` pointing to it is created, and then assigned to the requesting process.
Then a `SemDescriptorPointer` linked to the previous `SemDescriptor` is created, and inserted in the semaphore's list of all the `SemDescriptor` pointing to it.  

#### Notes
If `count` is specified but `DSOS_CREATE` is not, it will totally be ignored