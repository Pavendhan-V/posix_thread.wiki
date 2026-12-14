# POSIX Thread

POSIX Thread is a standard Linux/POSIX API used to create and manage multiple threads within single process.

## Thread Creation
**1.Thread Creation**
pthread_create()

**2. Thread Termination**
pthread_exit()

**3. Thread Joining**
pthread_join()

**4. Thread Detaching**
pthread_detach()

**5. Thread Identification**
pthread_self()
pthread_equal()

**6. Thread Cancellation**
pthread_cancel()
pthread_testcancel()

**7. Mutex**
pthread_mutex_init()
pthread_mutex_lock()
pthread_mutex_trylock()
pthread_mutex_timedlock()
pthread_mutex_unlock()
pthread_mutex_destroy()

**8. Mutex Attributes**
pthread_mutexattr_init()
pthread_mutexattr_destroy()
pthread_mutexattr_settype()
pthread_mutexattr_setprotocol()
pthread_mutexattr_setrobust()

Mutex types
1. PTHREAD_MUTEX_NORMAL
2. PTHREAD_MUTEX_ERRORCHECK
3. PTHREAD_MUTEX_RECURSIVE
4. PTHREAD_MUTEX_DEFAULT

**9. Condition Variables**
pthread_cond_init()
pthread_cond_wait()
pthread_cond_signal()
pthread_cond_broadcast()
pthread_cond_timedwait()
pthread_cond_destroy()


**10. Read-Write Locks**
pthread_rwlock_init()
pthread_rwlock_rwlock_rdlock()
pthread_rwlock_wrlock()
pthread_rwlock_unlock()

**11. Spinlocks**
pthread_spin_init()
pthread_spin_lock()
pthread_spin_unlock()
pthread_spin_destroy()

**12. Barriers**
pthread_barrier_init()
pthread_attr_setstacksize()

**13. Scheduling**
pthread_setschedparam()
pthread_getschedparam()

**14. Thread-Specific Data**
pthread_key_create()
pthread_setspecific()
pthread_getpecific()

**15. Once Initialization**
pthread_once()
















