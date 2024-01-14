Welcome to the Multi-Processing-and-Multi-Threading-Parallel-Processing- wiki!


# Parallel processing specifically refers to the simultaneous execution of multiple tasks using parallel hardware or processors. Multiprocessing refers to the concurrent execution of multiple processes in a system with multiple processors or cores. Therefore, Parallel processing needs synchronization

    #### Multi threading example

    import threading
    import time

    # Function to simulate an I/O-bound task
    def io_task(task_id):
        print(f"Starting I/O-bound task {task_id}")
        time.sleep(5)  # Simulate I/O-bound task taking 2 seconds
        print(f"Finished I/O-bound task {task_id}")



    if __name__ == "__main__":
        # Create multiple threads to execute I/O-bound tasks concurrently
        threads = [] #creates an empty list threads. This list will be used to keep references to the individual thread objects that will be 
    created in the loop
        num_tasks = 5

        for i in range(num_tasks):
            thread = threading.Thread(target=io_task, args=(i,))
    # args is used to pass arguments to the target function (io_task in this case) that will be executed within the thread. 
    #i is necessary to denote that it's not a tuple with one element; otherwise, (i) would be interpreted as just i        
    #The args=(i,) parameter passes the value i as an argument to io_task for each thread created in the loop.
 
            threads.append(thread) #is used to add the thread object created by threading.Thread() into the threads list
     #without it the code will still create and start the threads, but it won't keep references to those thread objects.
       
             thread.start()#thread.start() initiates the execution of the io_task function within a new thread.

        # Wait for all threads to complete
        for thread in threads:
             thread.join() #used for waiting for all threads to be complete

         print("All tasks completed")

<img width="1022" alt="Screen Shot 2024-01-13 at 11 14 59 PM" src="https://github.com/mousavibehnam85/Multi-Processing-and-Multi-Threading-Parallel-Processing-/assets/154640858/da434fe4-553e-4b2b-a025-08664cf5d3eb">


# Another very similar code:

     #### Parallelism

     import threading
     import time

      # Function to simulate a task that takes some time
     def task(task_id):
         print(f"Task {task_id} started")
         time.sleep(4)  # Simulate the task taking 2 seconds
         print(f"Task {task_id} finished")

     if __name__ == "__main__":
         num_tasks = 5

         # Creating and starting threads to execute tasks
         threads = []
         for i in range(num_tasks):
             thread = threading.Thread(target=task, args=(i,))# probably gives an index in a array form to thread variable
             threads.append(thread)
             thread.start()# executes what is written for thread = 

         # Waiting for all threads to complete
         for thread in threads:
             thread.join()

         print("All tasks completed")

<img width="1008" alt="Screen Shot 2024-01-13 at 11 25 29 PM" src="https://github.com/mousavibehnam85/Multi-Processing-and-Multi-Threading-Parallel-Processing-/assets/154640858/d772285a-9273-48bd-ac8c-95558e8d0736">

