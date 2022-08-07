# Synchronized 


* It is a modifier used for methods and block only.
* It allows only one thread at a time to work on a section of code thus allowing us to protect (variables) data from being corrupted by simultaneous modifications form different threads. Example : we have a variable 'a' and we want thread 1 to modify it so thread 2 will never know about changes done by thread 1 without synchronized keyword.
* The process by which we achieve data consistency is called **synchronization**.
* Synchronized variables are illegal and will give compilation error.
* Synchronized can't be used with constructor and give syntax error.

* 

* If a static method has Synchronized keyword then intrinsic lock is acquired on the class and not the object lock.

* Thread.sleep() inside the Synchronized method does not release the lock however wait() release the lock.

* If we want to execute 2 different methods of the same class using different threads then we can use **Synchronized block**

* We will not use Synchronized methods as every class has only one intrinsic/monitor block. That means if one thread is working in the Synchronized method then another thread can't work over it until the intrinsic lock.

*  If we want to run two different process which does not work on same class members then we can use Synchronized block.



* 


***



# CountDownLatch 

* Thread safe class

* It is used to make sure that a task waits for other threads before it starts. For example - a service where a main task can only start once all the required services have started.

*When we create a CountDownLatch we specify the number of threads it should wait for, and all such threads are required to do count down by calling countdownLatch.countdown() and as soon as the count reached zero the waiting task starts running.


   >> public void countDown()
Decrements the count of the latch, releasing all waiting threads if the count reaches zero.
If the current count is greater than zero then it is decremented. If the new count is zero then all waiting threads are re-enabled for thread scheduling purposes.
If the current count equals zero then nothing happens.

   >> public CountDownLatch(     int count )
Constructs a CountDownLatch initialized with the given count.
Params:
count – the number of times countDown must be invoked before threads can pass through await
Throws:
IllegalArgumentException – if count is negative


   >> public void await()
throws InterruptedException
Causes the current thread to wait until the latch has counted down to zero, unless the thread is interrupted.
If the current count is zero then this method returns immediately.
If the current count is greater than zero then the current thread becomes disabled for thread scheduling purposes and lies dormant until one of two things happen:
The count reaches zero due to invocations of the countDown method; or
Some other thread interrupts the current thread.






* * * * * * *   