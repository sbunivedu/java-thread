# Java Threads: Concurrency, Synchronization, and Shared Data

## Lab Objectives

In this lab, you will experiment with Java threads and investigate the challenges of writing programs that perform multiple tasks concurrently.

By the end of this lab, you should be able to:

1. Explain how multiple threads execute within a Java program.
2. Describe why the order of thread execution is not always predictable.
3. Identify race conditions when multiple threads access shared data.
4. Explain how synchronization and Java monitors help protect shared data.
5. Compare manually synchronized data structures with built-in thread-safe data structures.
6. Reason about the correctness of concurrent programs.

## Part 1: Two Threads

**Example: `TwoThreadsTest.java`**

This program creates two threads using the `SimpleThread` class, which extends Java's `Thread` class.

Each thread executes the same `run()` method. The method prints the thread's name and a counter from 0 to 9.

### Experiment

Compile and run the program:

```
javac TwoThreadsTest.java
java TwoThreadsTest
```

Run the program several times and observe the output.

### Questions

1. Does the output look exactly the same every time you run the program? If not, what differences do you observe?
2. Why are the output lines from the two threads interleaved rather than appearing as two completely separate groups?
3. Look at the counter values printed by each thread. Does each thread print its own values in the correct order (0, 1, 2, ..., 9)? Explain why.
4. Imagine that you have two threads performing different tasks. Does Java guarantee which thread will execute first or how much time each thread gets to execute? Explain.
5. Does having two threads necessarily mean that the computer is executing two instructions at exactly the same time? What is the difference between concurrency and parallelism?

**Think about it:** Why might a programmer want to divide a program into multiple threads instead of executing everything sequentially?

## Part 2: Using the Runnable Interface

**Example: `TwoRunnablesTest.java`**

This program performs essentially the same task as the previous example, but it uses the `Runnable` interface instead of extending the `Thread` class.

In Java, a class can extend only one parent class. If a class already extends another class, it cannot also extend `Thread`.

The `Runnable` interface provides an alternative. A class that implements `Runnable` defines a `run()` method. We can then pass an instance of that class to a `Thread` object.

### Experiment

Compile and run the program:

```
javac TwoRunnablesTest.java
java TwoRunnablesTest
```

Compare the output with Part 1.

### Questions

1. What is similar about the two implementations?
2. What is different about how the threads are created?
3. Why might implementing `Runnable` be more flexible than extending `Thread`?
4. Does using `Runnable` change how the two threads execute? Explain.

**Think about it:** The `Thread` class represents a thread of execution, while `Runnable` represents a task that can be executed by a thread. Why might it be useful to separate these two responsibilities?

## Part 3: Sharing Data Between Threads

**Example: `Counter.java`**

So far, the threads have performed independent tasks. What happens when multiple threads need to access and modify the same data?

In this example, two threads share a single `Counter` object:

- One thread increments the counter 800 times.
- The other thread decrements the counter 800 times.

Since the number of increments and decrements is equal, what should the final counter value be?

### Experiment

Compile and run the program:

```
javac Counter.java
java Counter
```

Run the program multiple times. Pay attention to the final counter value.

### Questions

1. What is the expected final value of the counter? Why?
2. Does the program always produce the expected result?
3. If the final value is incorrect, what might have happened?
4. Both threads call methods on the same `Counter` object. Why doesn't Java automatically prevent them from interfering with each other?
5. Consider the statement:
   ```
   c++;
   ```
   Is this necessarily one indivisible operation? What could happen if two threads execute this statement concurrently?
6. The `main()` method calls `join()` on both threads. What does `join()` accomplish? Does it prevent the race condition? Explain.

**Think about it:** A program may produce the correct result in one execution and an incorrect result in another. Does seeing the correct output once prove that a concurrent program is correct? Why or why not?

## Part 4: Producer-Consumer Problem (Without Synchronization)

**Example: `ProducerConsumer.java`**

The Producer-Consumer problem is a classic example of communication between concurrent tasks.

In this example, multiple producer threads and consumer threads share a common queue (implemented using a `LinkedList`).

- **Producer:** Creates messages and adds them to the queue.
- **Consumer:** Removes messages from the queue and processes them.

The queue acts as a shared communication buffer between producers and consumers.

The program uses the `Queue` interface, which allows the underlying data structure to be changed without changing how producers and consumers interact with it.

### Understanding the Program

Each producer creates `NUM_MESSAGES` messages and adds them to the shared queue.

Each consumer attempts to retrieve `NUM_MESSAGES` messages.

A consumer first checks whether the queue is empty. If it is not empty, the consumer removes a message. Otherwise, it tries again.

This repeated checking is called **busy waiting**. Notice that a consumer may spend CPU time repeatedly checking the queue without accomplishing useful work.

### Experiment

Compile and run the program:

```
javac ProducerConsumer.java
java ProducerConsumer
```

The initial configuration has:

- 5 producers
- 5 consumers
- 3 messages per producer
- 3 messages per consumer

Calculate the expected number of messages produced and consumed.

Run the program at least 10 times.

### Questions

1. How many messages should be produced in total? How many should be consumed?
2. Does the program always consume all the messages successfully?
3. Are there any leftover messages in the queue? Does the program always produce the same result?
4. Sometimes you may see a `NoSuchElementException` or `NullPointerException`. What might cause these exceptions?
5. Consider the following sequence of operations:
   - Consumer A checks whether the queue is empty.
   - Consumer B checks whether the queue is empty.
   - Both consumers see that the queue contains one message.
   - Both consumers attempt to remove that message.

   What could happen? Can both consumers successfully remove the same message?
6. Why is checking whether a queue is empty and then removing an element a potentially dangerous approach when multiple threads access the queue?

### Increase the Contention

Modify the following constants in `ProducerConsumer.java`:

```
private static int NUM_MESSAGES = 3;
private static int NUM_PRODUCERS = 5;
private static int NUM_CONSUMERS = 5;
```

Try increasing the number of producers and consumers. For example, use 15 producers and 15 consumers.

Run the program several more times.

7. Does increasing the number of threads make the problem easier to reproduce? Why do you think that is?
8. What does this experiment tell you about the reliability of a program that accesses shared data without synchronization?

**Think about it:** The problem is not necessarily that individual threads have incorrect instructions. Each thread may be doing exactly what it was programmed to do. Why can the combined behavior of multiple threads still be incorrect?

## Part 5: Producer-Consumer Problem (Using a Java Monitor)

**Example: `ProducerConsumer2.java`**

In Part 4, multiple threads accessed a shared queue without coordinating their operations. This introduced race conditions.

One solution is to use a **monitor** to control access to the shared data.

Java provides the `synchronized` keyword to implement mutual exclusion. When a thread enters a synchronized method, it must acquire the lock associated with that object's monitor. Only one thread at a time can execute synchronized methods protected by the same object's lock.

The `SafeBuffer` class in this example wraps the `LinkedList` queue and provides synchronized methods for adding and removing messages.

### Understanding the Solution

Examine the `SafeBuffer` class.

The `add()` method is declared as:

```
synchronized public void add(String message)
```

The `remove()` method is also synchronized.

This ensures that only one thread at a time can execute either method on the same `SafeBuffer` object.

However, mutual exclusion alone is not enough. A consumer should not have to repeatedly check an empty queue.

Java provides two additional methods for coordinating threads:

- `wait()` — Causes the current thread to wait and releases the monitor lock.
- `notifyAll()` — Wakes up all threads waiting on the same monitor. Those threads must compete to acquire the lock again.

In this example:

- If a consumer finds the queue empty, it calls `wait()`.
- When a producer adds a message, it calls `notifyAll()`.
- Awakened consumers compete for the lock and check whether they can remove a message.

Notice that `wait()` is called inside a `while` loop:

```
while (buffer.isEmpty()) {
    try {
        wait();
    } catch (InterruptedException e) {}
}
```

### Experiment

Compile and run the program:

```
javac ProducerConsumer2.java
java ProducerConsumer2
```

Run the program several times. You may also increase the number of producers and consumers.

### Questions

1. Does this version consistently consume all the messages? How does its behavior compare with Part 4?
2. What problem does the `synchronized` keyword solve?
3. Why does the consumer call `wait()` when the queue is empty instead of repeatedly checking the queue?
4. When a thread calls `wait()`, what happens to the monitor lock? Why is releasing the lock important?
5. Why is `wait()` called inside a `while` loop instead of an `if` statement?
6. Suppose a producer adds one message and calls `notifyAll()`. Two consumers are waiting for a message. Both consumers wake up.
   - Which consumer gets the lock first?
   - What happens if the first consumer removes the only message?
   - What happens when the second consumer gets the lock?
7. Why is `notifyAll()` called after adding a message? What would happen if the producer did not notify waiting consumers?
8. Why does `notifyAll()` not guarantee that all awakened consumers will successfully retrieve a message?

### Reasoning Challenge

Consider this situation:

1. The queue is empty.
2. Consumers A and B are waiting.
3. Producer P adds one message and calls `notifyAll()`.
4. Consumer A obtains the lock first and removes the message.
5. Consumer B obtains the lock afterward.

Explain why the `while` loop makes this solution safe.

**Think about it:** This solution works, but programmers must carefully implement locking, waiting, and notification. What could go wrong if a programmer forgets one of these steps?

## Part 6: Producer-Consumer Problem (Using a Thread-Safe Queue)

**Example: `ProducerConsumer3.java`**

Java provides built-in thread-safe data structures that handle synchronization internally.

In this example, we use `ArrayBlockingQueue`, which implements the `BlockingQueue` interface.

Unlike the previous solution, programmers do not need to explicitly implement `synchronized`, `wait()`, or `notifyAll()`.

Two important methods are:

- `put(message)` — Adds a message to the queue. If the queue is full, the producer waits until space becomes available.
- `take()` — Removes and returns a message. If the queue is empty, the consumer waits until a message becomes available.

The queue automatically coordinates access between producers and consumers.

### Experiment

Compile and run the program:

```
javac ProducerConsumer3.java
java ProducerConsumer3
```

Notice that this example uses:

- 15 producers
- 15 consumers
- 3 messages per producer
- 3 messages per consumer
- A queue capacity of 10

Run the program several times.

### Questions

1. Does the program successfully consume all the messages? Are there any leftover messages?
2. What happens when a producer tries to add a message to a full queue?
3. What happens when a consumer tries to remove a message from an empty queue?
4. Compare the implementation of `ProducerConsumer2.java` and `ProducerConsumer3.java`. Which one requires more synchronization code?
5. What responsibilities does `ArrayBlockingQueue` take away from the programmer?
6. Does using a thread-safe data structure mean that every possible concurrent program using it is automatically correct? Explain your answer.

**Think about it:** Why might a programmer prefer a built-in thread-safe data structure instead of implementing synchronization manually? Are there situations where manually implementing synchronization might still be necessary?

## Part 7: Readers and Writers Problem

**Example: `ReaderWriter.java`**

Another classic concurrency problem is the Readers and Writers problem.

Imagine that multiple threads need to access a shared database.

There are two types of threads:

- **Readers:** Read information from the database. Multiple readers can read simultaneously.
- **Writers:** Modify information in the database. Only one writer can write at a time, and no readers can access the database while a writer is writing.

The program must enforce two conditions:

1. Multiple readers can access the database simultaneously, provided that no writer is accessing it.
2. A writer must have exclusive access to the database. No other reader or writer can access it while the writer is writing.

The `Database` class implements this coordination using Java's `synchronized`, `wait()`, and `notifyAll()` mechanisms.

### Understanding the Program

Examine the `read()` and `write()` methods in `ReaderWriter.java`.

Pay particular attention to:

- How the number of active readers is maintained.
- Why readers increment the reader count before reading.
- Why readers decrement the count after reading.
- Why writers must wait while the reader count is not zero.
- Why the `write()` method is synchronized.

### Experiment

Compile and run the program:

```
javac ReaderWriter.java
java ReaderWriter 5 3
```

The two command-line arguments specify the number of readers and writers.

Try different configurations, such as:

```
java ReaderWriter 2 5
java ReaderWriter 10 2
java ReaderWriter 5 5
```

Observe the messages printed to the console.

**Important:** This example runs continuously. Stop it using `Ctrl+C` when you have observed enough output.

### Questions

1. Can two readers read simultaneously? How can you tell from the output?
2. Can two writers write simultaneously? What in the implementation prevents this?
3. Can a reader start reading while a writer is writing? Why or why not?
4. Why does a writer need to wait until the reader count becomes zero?
5. Why do readers use synchronized blocks when updating the reader count?
6. Consider a writer that is waiting for all readers to finish. Can another reader start reading before the writer obtains the lock? Explain how this might happen.
7. Is it possible for a writer to wait for a very long time because readers keep arriving? What is this problem called?
8. How could you use the program's output to check whether the mutual exclusion requirements are being satisfied?

### Reasoning Challenge

Suppose the program has three readers and two writers.

Consider the following sequence:

1. Reader A starts reading.
2. Reader B starts reading.
3. Writer X attempts to write.
4. Reader C attempts to read.
5. Reader A finishes reading.
6. Reader B finishes reading.

Explain which threads are allowed to proceed at each step and why.

**Think about it:** Concurrency is not just about making multiple tasks run at the same time. It is also about deciding which tasks are allowed to access shared resources and when.

## Final Reflection: Understanding Concurrency

After completing all seven parts, answer the following questions in your own words.

1. What is the biggest difference between executing a program sequentially and executing it using multiple threads?
2. What is a race condition? Give an example from this lab.
3. Why is it difficult to test concurrent programs? Why might a program work correctly during one execution but fail during another?
4. Explain the relationship between mutual exclusion and synchronization. Are they the same thing?
5. Compare the three approaches to the Producer-Consumer problem:
   - Unsynchronized shared queue
   - Monitor-based synchronization
   - Built-in `ArrayBlockingQueue`

   What are the advantages and disadvantages of each approach?
6. What responsibilities should a programmer consider when designing a program that uses multiple threads and shared data?
7. Imagine you are developing a program that allows multiple users to access the same database. What problems could occur if multiple users attempt to read and modify the same information simultaneously? How might the concepts from this lab help you design a reliable solution?

**Final takeaway:** Multiple threads can improve responsiveness and allow programs to perform concurrent tasks. However, when threads share data, the programmer must carefully coordinate their interactions to ensure that the program behaves correctly and consistently.

## Submission

Please add a `result.txt` file with your answers to the questions.
