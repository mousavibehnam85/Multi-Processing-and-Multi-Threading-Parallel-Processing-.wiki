# The error that occurs here when trying to run multiprocessing code in an environment where the target function (cpu_task in this case) is defined in the __main__ module. you can define the cpu_task function in a separate module (not in the __main__ module) and import it in your script. 

     #### Multiprocessing

     import multiprocessing
     import os
     import time

     # Function to simulate a CPU-bound task
     def cpu_task(task_id):
         print(f"Task {task_id} running in process ID {os.getpid()}")
         start_time = time.time()
         # Simulate a CPU-bound task
         for _ in range(10 ** 7):  #is a loop that iterates a very large number of times
             pass
         end_time = time.time()
         print(f"Task {task_id} finished in {end_time - start_time:.4f} seconds")

     if __name__ == "__main__":
         num_processes = 4

         # Create and start multiple processes to execute CPU-bound tasks
         processes = []
         for i in range(num_processes):
             process = multiprocessing.Process(target=cpu_task, args=(i,))
             processes.append(process)
             process.start()

         # Wait for all processes to complete
         for process in processes:

# process.join() method is used to wait for each individual process to complete before moving on
             process.join()

         print("All tasks completed")

<img width="1014" alt="Screen Shot 2024-01-13 at 11 30 02 PM" src="https://github.com/mousavibehnam85/Multi-Processing-and-Multi-Threading-Parallel-Processing-/assets/154640858/bd75c8e9-c3b6-45a4-acd0-e7c0c0e770d1">


# The problem is solved by geneating a "tasks.py" file