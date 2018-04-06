# Excerpt
This is the syscall in charge of the opening and the creation of semaphores

# Signature
`int disastros_openSemaphore(int semaphore_id, int oflag);`  
`int disastros_openSemaphore(int semaphore_id, int oflag, int count);`

# Description
Depending on the _flags_ specified in the `oflag` variable the `disastros_openSemaphore` acts differently:
- `oflag = DSOS_CREATE` => A new `Semaphore` with a `semaphore_id` **id** and an initial **count** equal to `count` is created. If a `Semaphore` with the same **id** already exists `DSOS_ESEMAPHORECREATE` _error_ is returned
- `oflag = DSOS_EXCL` => It is checked whether the process requesting the opening of the `Semaphore` is the only one owning it, otherwise `DSOS_ESEMAPHORENOEXCL` _error_ is returned

Once the `Semaphore` is retrieved a `SemDescriptor` pointing to it is created, and then assigned to the requesting _process_.
Then a `SemDescriptorPointer` linked to the previous `SemDescriptor` is created, and inserted in the `Semaphore`'s list of all the `SemDescriptor` pointing to it.  

If everything goes smooth the `(int) descriptor` of the `Semaphore` is returned

### Notes
If `count` is specified but `DSOS_CREATE` is not, it will totally be ignored

#### Assigned to 
[@andrea_tulimiero](https://github.com/andreatulimiero)