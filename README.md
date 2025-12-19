# Threads in a sequence

Runs several threads that print some string in the sequence they were created. 

Every thread receives one object to wait on and another object to notify the next thread in the sequence. 

```java
package dev.dansmolik;


import java.util.ArrayList;
import java.util.List;

public class Main {
    final static int ITERATIONS = 100;

    static void main() throws InterruptedException {

        // Different functions that the threads will print in the order they are added in this list
        List<IterationValueCalculator> iterationValueCalculators = new ArrayList<>();
        iterationValueCalculators.add((value) -> Character.toString((char) (value % ('Z' - 'A' + 1) + 'A')));
        iterationValueCalculators.add(Integer::toString);
        iterationValueCalculators.add((value) -> value % 2 == 0 ? "**" : "--");
        iterationValueCalculators.add((value) -> value % 3 == 0 ? "__" : "--");
        iterationValueCalculators.add((value) -> "\n");

        final int tCount = iterationValueCalculators.size();

        // Add one semaphore for every thread
        List<Object> semaphores = new ArrayList<>();
        for (int i = 0; i < tCount; i++) {
            semaphores.add(new Object());
        }

        // Add and run threads
        List<Thread> threads = new ArrayList<>();
        for (int i = 0; i < tCount; i++) {
            Thread thread = new Thread(
                    new MyRunnable(
                            semaphores.get(i),
                            semaphores.get((i + 1) % tCount),
                            i == 0,
                            iterationValueCalculators.get(i)
                    )
            );
            threads.add(thread);
            thread.start();
        }

        // Wait for all threads to be finished
        for (Thread t : threads) {
            t.join();
        }
    }

    @FunctionalInterface
    private interface IterationValueCalculator {

        String getIterationValue(int value);
    }

    private record MyRunnable(Object waitSemafor, Object notifySemafor, boolean firstThread,
                              IterationValueCalculator iterationValueCalculator) implements Runnable {

        @Override
        public void run() {
            try {
                if (!firstThread) {
                    synchronized (waitSemafor) {
                        waitSemafor.wait();
                    }
                }

                for (int i = 0; i < ITERATIONS; i++) {
                    IO.print(iterationValueCalculator.getIterationValue(i));

                    synchronized (notifySemafor) {
                        notifySemafor.notify();
                    }

                    synchronized (waitSemafor) {
                        waitSemafor.wait();
                    }
                }

                synchronized (notifySemafor) {
                    notifySemafor.notify();
                }
            } catch (InterruptedException e) {
                throw new RuntimeException(e);
            }
        }
    }
}

```