# RTOS (Real-Time Operating System): Sub-Topic List and Interview Questions

## 1. Fundamentals
1. What is an operating system
2. What is a real-time system
3. Hard, firm, and soft real-time
4. Real-time vs fast (determinism vs speed)
5. What is an RTOS
6. RTOS vs general-purpose OS (Linux, Windows)
7. RTOS vs bare-metal (super-loop)
8. Foreground/background (interrupts + main loop) systems
9. When to use an RTOS and when not to
10. Where RTOS is used (automotive, medical, industrial, IoT, aerospace, consumer)
11. Popular RTOSes (FreeRTOS, Zephyr, ThreadX, RTX, embOS, VxWorks, QNX, RIOT, NuttX, Micrium uC/OS)
12. RTOS selection criteria (footprint, license, certification, ecosystem)
13. RTOS licensing (MIT, Apache, commercial, safety-certified)
14. RTOS architecture overview (kernel, scheduler, services)
15. Monolithic vs microkernel RTOS

## 2. Real-Time Concepts
16. Deadline, response time, latency
17. Jitter
18. Determinism and predictability
19. Worst-case execution time (WCET)
20. Periodic, aperiodic, and sporadic tasks
21. Task period, execution time, deadline, release time
22. CPU utilization
23. Throughput vs latency
24. Real-time constraints and timing analysis
25. Event-driven vs time-driven design

## 3. Tasks (Threads)
26. What is a task/thread
27. Task vs process vs thread
28. Task Control Block (TCB)
29. Task stack
30. Task states (Running, Ready, Blocked, Suspended, Deleted)
31. Task state transition diagram
32. Task creation and deletion
33. Task priorities
34. Task entry function and infinite loop structure
35. Task parameters
36. Static vs dynamic task creation
37. Task naming and handles
38. Idle task
39. Timer/daemon task
40. Task stack size selection
41. Stack overflow and detection
42. Stack high-water mark
43. Task suspend and resume
44. Task delete and resource cleanup
45. Task notifications
46. Task local storage
47. Task run-time statistics

## 4. Scheduling
48. What is a scheduler
49. Scheduling goals (determinism, fairness, utilization)
50. Preemptive scheduling
51. Cooperative scheduling
52. Round-robin scheduling
53. Time slicing
54. Priority-based preemptive scheduling
55. Fixed-priority vs dynamic-priority scheduling
56. Rate Monotonic Scheduling (RMS)
57. Earliest Deadline First (EDF)
58. Deadline Monotonic Scheduling
59. Least Laxity First
60. RMS schedulability test (utilization bound)
61. Response time analysis
62. Priority assignment strategies
63. Same-priority tasks behavior
64. Scheduler tick and tick rate
65. Tickless idle
66. Scheduler start and suspend/resume
67. Scheduler overhead
68. Multi-core scheduling (SMP, AMP)
69. Core affinity

## 5. Context Switching
70. What is a context switch
71. What is saved and restored (registers, stack pointer, PC)
72. Context switch on Cortex-M (PendSV)
73. SVC for first task start
74. SysTick for the tick interrupt
75. Context switch time and overhead
76. Triggering a context switch (yield, block, interrupt, preemption)
77. Initial task stack frame
78. FPU context handling
79. Context switch on 8-bit and other architectures
80. Cost of frequent context switching

## 6. Time Management
81. System tick
82. Tick counter and overflow
83. Task delay (vTaskDelay, osDelay)
84. Absolute delay vs relative delay (vTaskDelayUntil)
85. Periodic task implementation
86. Timeouts on blocking calls
87. Software timers
88. One-shot vs auto-reload timers
89. Timer callback context and restrictions
90. Hardware timers vs software timers
91. Timer accuracy and drift
92. Time conversion (ms to ticks)
93. Getting system time and timestamps
94. Real-time clock integration

## 7. Inter-Task Communication
95. Why communication and synchronization are needed
96. Shared memory
97. Message passing
98. Queues
99. Queue send, receive, peek
100. Queue blocking and timeouts
101. Queue from ISR
102. Queue by copy vs by reference
103. Queue sets
104. Mailboxes
105. Message queues in CMSIS-RTOS
106. Pipes and stream buffers
107. Message buffers
108. Event flags / event groups
109. Event group synchronization (rendezvous)
110. Task notifications as lightweight signaling
111. Pub-sub patterns
112. Producer-consumer problem
113. Data pass patterns (pointer passing, ownership)

## 8. Synchronization
114. Race condition
115. Critical section
116. Critical section implementation (disable interrupts, scheduler lock)
117. Atomic operations
118. Binary semaphore
119. Counting semaphore
120. Semaphore give from ISR
121. Mutex
122. Recursive mutex
123. Mutex vs binary semaphore
124. Mutex ownership
125. Spinlock (multi-core)
126. Read-write lock
127. Condition variables
128. Barriers
129. Gatekeeper task pattern
130. Resource sharing patterns
131. Semaphore usage for signaling vs mutual exclusion
132. Timeouts on locks

## 9. Priority Problems
133. Priority inversion
134. Famous example (Mars Pathfinder)
135. Priority inheritance protocol
136. Priority ceiling protocol
137. Immediate ceiling protocol
138. Unbounded priority inversion
139. Priority inheritance in mutexes
140. Priority inversion in interrupts and shared resources
141. Starvation
142. Priority assignment pitfalls

## 10. Deadlock and Concurrency Hazards
143. Deadlock
144. Four necessary conditions for deadlock
145. Deadlock prevention
146. Deadlock avoidance (Banker's algorithm)
147. Deadlock detection and recovery
148. Lock ordering
149. Livelock
150. Starvation
151. Dining philosophers problem
152. Readers-writers problem
153. Producer-consumer problem
154. Race conditions in shared data
155. Non-atomic operations
156. Reentrancy
157. Thread-safe functions
158. Thread-safe libraries (printf, malloc)
159. Memory barriers and visibility
160. Volatile vs atomic vs mutex

## 11. Interrupts and RTOS
161. Interrupts vs tasks
162. ISR design in an RTOS
163. Keeping ISRs short
164. Deferred interrupt processing
165. ISR to task signaling (semaphore, queue, notification)
166. Interrupt-safe (FromISR) APIs
167. Yield from ISR (portYIELD_FROM_ISR)
168. Interrupt priorities vs task priorities
169. Maximum syscall interrupt priority (FreeRTOS)
170. Interrupt nesting
171. Critical sections from ISR
172. Interrupt latency in RTOS
173. Interrupt masking by the kernel (BASEPRI)
174. Cortex-M interrupt priority setup for RTOS
175. Bottom-half / top-half model
176. Interrupt-driven drivers and DMA with RTOS

## 12. Memory Management
177. Static vs dynamic allocation in an RTOS
178. Heap management schemes (FreeRTOS heap_1 to heap_5)
179. Memory pools (fixed-block allocation)
180. Memory fragmentation
181. Memory leak
182. Stack memory per task
183. Stack usage analysis
184. Heap usage monitoring
185. malloc and free thread-safety
186. Custom allocators
187. Memory protection and MPU
188. Memory regions and linker script
189. Placement of RTOS objects (stack, TCB, queues)
190. Static allocation APIs (xTaskCreateStatic)
191. Out-of-memory handling and hooks
192. Cache and DMA buffer alignment

## 13. RTOS Kernel Internals
193. Kernel data structures (lists, ready lists, delayed lists)
194. Ready list per priority
195. Priority bitmap and CLZ for O(1) scheduling
196. Delayed task list and tick processing
197. Event lists (blocked tasks per object)
198. Kernel objects (queues, semaphores, mutexes, timers, event groups)
199. Kernel API layers
200. Kernel configuration file (FreeRTOSConfig.h)
201. Port layer (architecture-specific code)
202. Kernel startup sequence
203. Idle hook, tick hook, malloc-failed hook, stack-overflow hook
204. Kernel aware debugging
205. Kernel size and footprint
206. Scheduler suspension and locking
207. Kernel assert and error handling
208. Trace hooks

## 14. FreeRTOS (Detailed)
209. FreeRTOS overview and history
210. FreeRTOS source structure
211. FreeRTOSConfig.h options (configUSE_PREEMPTION, configTICK_RATE_HZ, configMAX_PRIORITIES, configMINIMAL_STACK_SIZE, configTOTAL_HEAP_SIZE, configUSE_MUTEXES, ...)
212. Task APIs (xTaskCreate, vTaskDelete, vTaskDelay, vTaskDelayUntil, vTaskSuspend, vTaskResume, vTaskPrioritySet)
213. Queue APIs (xQueueCreate, xQueueSend, xQueueReceive, xQueueSendFromISR)
214. Semaphore APIs (xSemaphoreCreateBinary, xSemaphoreCreateMutex, xSemaphoreTake, xSemaphoreGive)
215. Software timer APIs (xTimerCreate, xTimerStart)
216. Event group APIs
217. Task notification APIs
218. Stream and message buffers
219. Heap schemes
220. FreeRTOS on Cortex-M (ports, interrupt priority rules)
221. FreeRTOS MPU port
222. FreeRTOS-Plus libraries (TCP, CLI, FAT)
223. AWS FreeRTOS / IoT libraries
224. FreeRTOS tickless mode
225. FreeRTOS trace and runtime stats
226. FreeRTOS SMP
227. CMSIS-RTOS v1 and v2 wrapper over FreeRTOS

## 15. Other RTOSes
228. Zephyr (threads, work queues, devicetree, Kconfig)
229. Azure RTOS ThreadX
230. Keil RTX
231. uC/OS-II and uC/OS-III
232. embOS (SEGGER)
233. RIOT OS
234. NuttX (POSIX-like)
235. Mbed OS
236. VxWorks and QNX (large-scale RTOS)
237. RT-Thread
238. Linux with PREEMPT_RT
239. Comparison of RTOSes

## 16. CMSIS-RTOS API
240. What is CMSIS-RTOS
241. CMSIS-RTOS v1 vs v2
242. osKernelInitialize and osKernelStart
243. Thread APIs (osThreadNew, osThreadTerminate)
244. Delay and time APIs (osDelay, osDelayUntil)
245. Timers (osTimerNew)
246. Mutex, semaphore, event flags, message queue, memory pool APIs
247. Priority levels in CMSIS-RTOS
248. Portability benefits
249. STM32CubeMX with FreeRTOS (CMSIS-RTOS v2)

## 17. Design Patterns and Application Architecture
250. Task decomposition
251. Choosing tasks (by function, timing, priority, I/O)
252. Task granularity
253. Number of tasks vs overhead
254. Sensor-processing-actuator pipeline
255. State machines in tasks
256. Event-driven architecture
257. Active object pattern
258. Gatekeeper pattern
259. Command and response pattern
260. Producer-consumer pipelines
261. Master-slave task patterns
262. Supervisor/watchdog task
263. Logging task
264. Communication stack tasks (UART, CAN, TCP/IP)
265. Driver design with RTOS (blocking vs non-blocking)
266. Device driver with semaphores and queues
267. Layered architecture (HAL, drivers, middleware, application)
268. Avoiding global variables
269. Handling shared peripherals (SPI, I2C bus sharing)
270. Message-based design vs shared-variable design
271. Priority assignment guidelines
272. Designing for testability

## 18. Peripherals and Drivers with RTOS
273. UART with RTOS (queue + ISR + task)
274. UART DMA with idle detection and RTOS
275. SPI and I2C with RTOS (mutex for bus sharing)
276. ADC with DMA and RTOS
277. Timer-triggered tasks
278. GPIO interrupts and task notification
279. Ethernet and TCP/IP stack with RTOS (lwIP)
280. USB stack with RTOS
281. File system (FatFs) with RTOS
282. CAN with RTOS
283. Display (LVGL, TouchGFX) with RTOS
284. Low-power (tickless) and peripherals
285. Blocking vs non-blocking driver APIs
286. Thread-safe printf and logging

## 19. Low Power and RTOS
287. Idle task and power saving
288. Tickless idle (suppressing ticks)
289. Entering sleep from idle hook
290. Wake-up from tick suppression
291. Timer drift compensation
292. Low-power mode selection by expected idle time
293. Using LPTIM or RTC as the tick source
294. Power management frameworks (Zephyr PM)
295. Peripheral power states with RTOS

## 20. Multi-Core and Advanced
296. SMP and AMP
297. Inter-core communication (mailboxes, shared memory, IPC, RPMsg)
298. Spinlocks and inter-core mutexes
299. Cache coherency with RTOS and DMA
300. Hypervisors and partitioned RTOS (ARINC 653)
301. Mixed-criticality systems
302. Memory protection (MPU) for tasks
303. Privileged and unprivileged tasks
304. Secure and non-secure worlds (TrustZone) with RTOS
305. Running Linux and RTOS together
306. POSIX threads (pthreads) on RTOS
307. C++ with RTOS (threads, RAII locks)
308. Coroutines and async frameworks vs RTOS

## 21. Timing, Analysis, and Profiling
309. CPU load measurement
310. Task execution time measurement
311. Run-time statistics
312. Cycle counting with DWT
313. Tracing tools (SEGGER SystemView, Percepio Tracealyzer, Tracealyzer for FreeRTOS)
314. Event tracing and timeline analysis
315. Measuring context switch time
316. Measuring interrupt latency
317. Measuring jitter
318. Schedulability analysis
319. Stack usage analysis tools
320. Static analysis for concurrency issues
321. Logic analyzer and GPIO toggling for timing

## 22. Safety and Certification
322. Safety-critical RTOS requirements
323. Safety-certified RTOS (SafeRTOS, ThreadX, QNX, Zephyr safety)
324. IEC 61508, ISO 26262, DO-178C, IEC 62304
325. MISRA C for RTOS code
326. Freedom from interference
327. Watchdog integration with RTOS
328. Task monitoring (heartbeat, deadline monitoring)
329. Fault handling and recovery
330. Fail-safe states
331. Deterministic memory (no dynamic allocation)
332. Static analysis and coverage

## 23. Security
333. Secure boot with RTOS
334. Secure OTA updates
335. Isolation (MPU, TrustZone)
336. Secure communication stack (TLS)
337. Safe handling of untrusted input
338. Stack canaries and hardening

## 24. Tools and Development
339. IDEs and toolchains (STM32CubeIDE, Keil, IAR, VS Code, PlatformIO)
340. RTOS-aware debugging (thread and task views)
341. Debugging deadlocks
342. Debugging stack overflows
343. Debugging hard faults in RTOS
344. Assertion and logging strategies
345. Simulators and emulators (QEMU, Renode)
346. Unit testing with RTOS (mocking)
347. Continuous integration for embedded RTOS projects
348. Code organization and build systems (CMake, Make, West)

## 25. Debugging and Common Mistakes
349. Stack too small
350. Stack overflow undetected
351. Calling non-ISR APIs from ISR
352. Calling blocking APIs in ISR
353. Wrong interrupt priority (above max syscall priority)
354. Forgetting to start the scheduler
355. Heap exhausted
356. Using a mutex from ISR
357. Priority inversion
358. Deadlock
359. Forgetting to give a semaphore
360. Missing timeouts on blocking calls
361. Busy-wait loops starving lower-priority tasks
362. Starvation of idle task
363. Tick rate too high or too low
364. Calling vTaskDelay inside a critical section
365. Non-reentrant library functions
366. Shared variables without protection
367. Timer callbacks that block
368. Long-running ISRs
369. Wrong priority assignment
370. Task never yielding
371. Unbounded queue growth or queue full
372. Memory corruption by buffer overflow
373. Stack alignment issues
374. Hard fault inside kernel code
375. printf in tasks without thread-safety
376. Debugging techniques

## 26. Practice and Projects
377. Create two tasks that blink LEDs at different rates
378. Task priorities experiment
379. vTaskDelay vs vTaskDelayUntil experiment
380. Queue between producer and consumer tasks
381. ISR to task using a binary semaphore
382. ISR to task using task notification
383. Mutex protecting shared resource (UART printing)
384. Demonstrate priority inversion and fix with a mutex
385. Create a deadlock and fix it
386. Event groups for multi-condition synchronization
387. Software timer applications
388. UART command line interface task
389. Sensor sampling pipeline (ADC, DMA, queue, processing task)
390. Stack overflow detection experiment
391. CPU load and runtime statistics display
392. Tickless idle low-power demo
393. Implement a minimal round-robin scheduler (PendSV)
394. Implement a priority-based scheduler with a bitmap
395. Implement a simple RTOS kernel (tasks, delay, semaphore)
396. Data logger with RTOS and file system
397. IoT node with RTOS (sensor, network, OTA)
398. Motor control with real-time tasks
399. Mini projects and exercises

---

# RTOS Interview Questions (Basic to Advanced, All Topics, Including Corner Cases)

Questions only, grouped by topic. Within each section, questions go from basic to advanced.


## Q1. RTOS Basics and Concepts
1. What is an operating system? What are its main functions?
2. What is a real-time system? What is a real-time operating system?
3. What is the difference between hard, firm, and soft real-time? Give examples of each.
4. What is the difference between a real-time system and a fast system?
5. What is determinism? Why is it more important than average speed?
6. What is the difference between an RTOS and a general-purpose OS (GPOS)?
7. What is the difference between an RTOS and a bare-metal super-loop?
8. What is a foreground/background system?
9. What are the advantages of using an RTOS?
10. What are the disadvantages of using an RTOS (RAM, ROM, overhead, complexity)?
11. When should you use an RTOS and when should you not?
12. What are examples of popular RTOSes?
13. What is the difference between FreeRTOS, Zephyr, ThreadX, and embedded Linux?
14. What is the difference between an RTOS kernel and an RTOS middleware?
15. What is the difference between monolithic and microkernel RTOS?
16. What is the footprint of a typical RTOS (ROM/RAM)?
17. What is POSIX? Do RTOSes support it?
18. What is CMSIS-RTOS? Why is it useful?
19. How do you choose an RTOS for a project?
20. What is an RTOS port? What does the port layer contain?
21. What is the difference between a kernel and a scheduler?
22. What is the difference between an event-driven and a time-driven system?
23. What is the difference between a process and a thread on an MCU RTOS?
24. What is the difference between a task and an ISR?
25. What is the difference between multitasking, multiprocessing, and multithreading?
26. What is concurrency vs parallelism?
27. What is the difference between cooperative and preemptive multitasking?
28. What is the difference between static and dynamic RTOS object creation?

## Q2. Real-Time Concepts
29. What is a deadline? What is a missed deadline?
30. What is latency? What is response time? What is jitter?
31. What is interrupt latency? What is scheduling latency? What is dispatch latency?
32. What is WCET? How do you measure or estimate it?
33. What are periodic, aperiodic, and sporadic tasks?
34. What is CPU utilization? How is it computed for periodic tasks?
35. What is the difference between throughput and latency?
36. What is schedulability? How do you verify that a task set is schedulable?
37. What is a time-triggered vs event-triggered architecture?
38. What is a watchdog's role in real-time systems?
39. How do you design a system with a hard deadline of 1 ms?
40. What causes jitter in an RTOS-based system?
41. How do you reduce latency in an RTOS application?
42. What is the difference between real-time performance and RTOS overhead?

## Q3. Tasks and Threads
43. What is a task? What is a thread?
44. What is a Task Control Block (TCB)? What does it contain?
45. What are the task states (Running, Ready, Blocked, Suspended, Deleted)?
46. Draw and explain the task state transition diagram.
47. What is the difference between Blocked and Suspended?
48. What is the difference between Ready and Running?
49. How do you create a task in FreeRTOS? What are the parameters of `xTaskCreate`?
50. What is the task entry function? Why is it an infinite loop?
51. What happens if a task function returns?
52. How do you delete a task? What happens to its resources (memory, mutexes, queues)?
53. What happens when a task deletes itself? Who frees its TCB and stack?
54. What is the idle task? What is its priority? What does it do?
55. What is the timer (daemon) task in FreeRTOS?
56. What is the difference between `xTaskCreate` and `xTaskCreateStatic`?
57. How do you pass parameters to a task? What are the pitfalls (passing pointers to local variables)?
58. How do you choose a task stack size? How do you measure stack usage?
59. What is the stack high-water mark? How do you read it (`uxTaskGetStackHighWaterMark`)?
60. What is stack overflow? How is it detected (method 1 and 2 in FreeRTOS)?
61. What happens on stack overflow in a task?
62. How do you set and change task priorities?
63. What are task notifications? How do they differ from queues and semaphores?
64. What is thread-local storage?
65. What is a task handle? Why do you need it?
66. How many tasks can you create?
67. How do you suspend and resume a task? Can a task suspend itself?
68. Can a task be resumed from an ISR?
69. How do you get the list of tasks and their states (`vTaskList`)?
70. What is the run-time statistics feature? How do you measure CPU load per task?
71. What is task granularity? How do you decide how many tasks to use?
72. What are the costs of having too many tasks?
73. How do you decompose an application into tasks?
74. What is the difference between a task and a coroutine?
75. What is a one-shot task vs a periodic task?

## Q4. Scheduling
76. What is a scheduler? What does it do?
77. What are the scheduling goals?
78. What is preemptive scheduling? What is cooperative scheduling?
79. What is round-robin scheduling? What is time slicing?
80. What is priority-based preemptive scheduling?
81. What happens when two tasks of the same priority are ready (FreeRTOS time slicing)?
82. What happens when a higher-priority task becomes ready while a lower-priority one runs?
83. What is the difference between fixed-priority and dynamic-priority scheduling?
84. What is Rate Monotonic Scheduling (RMS)? What are its assumptions?
85. What is the RMS utilization bound (n(2^(1/n) - 1)) and about 69% limit?
86. What is Earliest Deadline First (EDF)? What is its utilization bound?
87. What is Deadline Monotonic Scheduling?
88. What is Least Laxity First?
89. How do you assign priorities in practice?
90. What is response time analysis?
91. What is the system tick? How does it relate to the scheduler?
92. What happens at each tick interrupt?
93. How do you choose the tick rate? What are the trade-offs of 100 Hz vs 1 kHz?
94. What is tickless idle? What are its benefits and complications?
95. How does the scheduler pick the next task in O(1) (priority bitmap and CLZ)?
96. What is the scheduler overhead?
97. What happens if all tasks are blocked? (Idle task runs)
98. What is scheduler suspension? What is the difference between suspending the scheduler and disabling interrupts?
99. How does the scheduler start (`vTaskStartScheduler`)? What happens if it returns?
100. What is SMP vs AMP scheduling?
101. What is priority inversion's relation to scheduling?
102. What is starvation? How do you prevent it?
103. What is a time-triggered scheduler (static schedule table)?
104. What is a cooperative scheduler's main limitation?
105. Can you mix preemptive and cooperative tasks?
106. How do you yield the CPU (`taskYIELD`)?
107. What is the scheduling policy of FreeRTOS by default?
108. How does a time-slice length relate to the tick period?
109. What is the difference between priority levels and priority numbers (higher number = higher priority in FreeRTOS, opposite in Cortex-M NVIC)?
110. What is an idle hook? What can you do inside it?

## Q5. Context Switching
111. What is a context switch? What is saved and restored?
112. Where is the context stored (task stack, TCB)?
113. How does a context switch work on ARM Cortex-M?
114. Why is PendSV used for the context switch?
115. Why is PendSV set to the lowest interrupt priority?
116. What is the role of SysTick in context switching?
117. What is the role of SVC in starting the first task?
118. What registers are saved automatically by hardware on Cortex-M? Which must be saved by software?
119. What is the initial stack frame of a new task?
120. How do you write the PendSV handler in assembly? Walk through it.
121. What is the role of PSP vs MSP in an RTOS?
122. What is the context switch time? How do you measure it?
123. What are the sources of context switch overhead?
124. How is the FPU context handled during a context switch (lazy stacking)?
125. When does a context switch happen (yield, block, unblock of higher priority, tick, ISR giving semaphore)?
126. Can a context switch happen inside an ISR? How (deferred via PendSV or `portYIELD_FROM_ISR`)?
127. What happens if a context switch occurs inside a critical section?
128. What is the cost of too-frequent context switching?
129. How does a context switch work on other architectures (AVR, MSP430, RISC-V, x86)?
130. What is the voluntary vs involuntary context switch?
131. What is a cooperative context switch?
132. How do you minimize context switches in a design?

## Q6. Time Management and Software Timers
133. How do you delay a task in an RTOS (`vTaskDelay`, `osDelay`)?
134. What is the difference between `vTaskDelay` and `vTaskDelayUntil`? Which gives a fixed period?
135. Why is a busy-wait delay loop bad in an RTOS?
136. What is the delay accuracy of `vTaskDelay(1)`? Why can it be shorter than 1 tick?
137. What happens when the tick counter overflows? How do kernels handle it?
138. What are software timers? How do they work?
139. What is the difference between a one-shot and an auto-reload timer?
140. In which context do timer callbacks run (timer daemon task)?
141. What restrictions apply to timer callbacks (no blocking calls)?
142. What is the timer command queue? What happens when it is full?
143. What is the difference between software timers and hardware timers?
144. How accurate are software timers? What affects their accuracy?
145. How do you implement a periodic task with precise timing?
146. How do you implement timeouts on blocking calls?
147. How do you implement a watchdog for tasks using timers?
148. How do you convert milliseconds to ticks (`pdMS_TO_TICKS`)? What if the tick rate is not 1 kHz?
149. How do you get the current time and uptime in an RTOS?
150. How do you integrate an RTC with an RTOS?
151. How do you measure time with higher resolution than the tick?
152. What is tick drift? How do you compensate for it?
153. What happens to timers when the scheduler is suspended?

## Q7. Inter-Task Communication
154. Why do tasks need to communicate?
155. What are the IPC mechanisms (queues, semaphores, mutexes, events, mailboxes, pipes, shared memory, notifications)?
156. What is a queue? How does it work (FIFO, copy by value)?
157. What happens when a task sends to a full queue? When it receives from an empty queue?
158. What are the timeouts in queue operations (0, portMAX_DELAY)?
159. What is the difference between queue by copy and by reference (pointer)?
160. What are the pitfalls of passing pointers through queues?
161. What is `xQueueSendToFront`, `xQueueOverwrite`, `xQueuePeek`?
162. What is a queue set? When do you use it?
163. What is a mailbox? How does it differ from a queue?
164. What is a stream buffer? What is a message buffer? When do you use each?
165. What is an event group (event flags)? How do you wait for multiple events (AND/OR)?
166. What is event group synchronization (rendezvous, `xEventGroupSync`)?
167. How many bits are in an event group (24 in FreeRTOS) and why?
168. What are task notifications? What are their advantages (speed, RAM)? What are their limitations?
169. When would you use a notification instead of a binary semaphore?
170. What is shared memory? What are the risks?
171. What is message passing vs shared-memory communication?
172. How do you pass large data between tasks?
173. How do you design a producer-consumer pipeline?
174. What is a publish-subscribe pattern? How do you implement it with an RTOS?
175. How do you send data from an ISR to a task?
176. How do you size a queue?
177. What happens to blocked tasks when a queue is deleted?
178. What is the order in which blocked tasks are unblocked (by priority, then FIFO)?
179. What is a pipe? How is it different from a queue?
180. What is the difference between asynchronous and synchronous message passing?
181. How do you implement request-response between tasks?

## Q8. Semaphores and Mutexes
182. What is a semaphore? What is a binary semaphore? What is a counting semaphore?
183. What is a mutex? What is the difference between a mutex and a binary semaphore?
184. Which of the two supports priority inheritance?
185. Which of the two has an owner? Who may release it?
186. What is a recursive mutex? When do you need one?
187. What happens if a task takes a non-recursive mutex twice? (deadlock)
188. What is the initial state of a binary semaphore vs a mutex in FreeRTOS?
189. When do you use a semaphore for signaling vs for mutual exclusion?
190. What is the use of a counting semaphore (resource counting, event counting)?
191. How do you implement ISR-to-task synchronization with a semaphore?
192. How do you use a semaphore to synchronize two tasks?
193. Can an ISR take a mutex? Why not?
194. Can an ISR give a semaphore? Which API?
195. What is a spinlock? When is it used (multi-core)?
196. What is a read-write lock?
197. What is a condition variable? Does FreeRTOS have one?
198. What is a barrier?
199. What is the gatekeeper task pattern? Why use it?
200. What is a critical section? How is it implemented (`taskENTER_CRITICAL`)?
201. What is the difference between a critical section and a mutex?
202. What is the difference between disabling interrupts and suspending the scheduler?
203. What is the cost of a critical section on latency?
204. What are the rules for keeping a critical section short?
205. What are atomic operations? Which operations are atomic on Cortex-M3 (LDREX/STREX)?
206. What is the difference between `volatile`, atomic, and mutex?
207. What are lock-free data structures? When are they safe?
208. What is the timeout on a mutex take? What should you do on timeout?
209. What happens if a task holding a mutex is deleted?
210. What happens if a mutex is given by a task that does not own it?
211. What is mutex ownership and why does it matter for priority inheritance?
212. What is semaphore overflow (giving a binary semaphore twice)?
213. What is a "lost wake-up" problem?
214. What is the lock granularity trade-off (coarse vs fine locks)?
215. What is a reentrant function? What is a thread-safe function? Are they the same?

## Q9. Priority Inversion and Related Problems
216. What is priority inversion? Explain with three tasks.
217. What is unbounded priority inversion?
218. Explain the Mars Pathfinder problem.
219. What is priority inheritance? How does it work?
220. What is priority ceiling protocol? What is immediate ceiling (highest locker)?
221. Compare priority inheritance and priority ceiling.
222. Does FreeRTOS implement priority inheritance? For which objects?
223. Can priority inheritance be nested or chained? What are its limits?
224. How do you avoid priority inversion by design?
225. Does priority inversion occur with binary semaphores? How can you fix it?
226. Can priority inversion involve interrupts?
227. What is starvation? What is aging?
228. What is the difference between priority inversion and deadlock?
229. How do you debug priority inversion?
230. What is disinheritance?

## Q10. Deadlock and Concurrency Problems
231. What is a deadlock? Give an example with two mutexes and two tasks.
232. What are the four necessary conditions for deadlock (mutual exclusion, hold and wait, no preemption, circular wait)?
233. How do you prevent deadlock?
234. What is lock ordering?
235. What is deadlock avoidance (Banker's algorithm)?
236. How do you detect and recover from deadlock?
237. What is livelock? How does it differ from deadlock?
238. What is starvation?
239. What is the dining philosophers problem? How do you solve it?
240. What is the readers-writers problem?
241. What is the producer-consumer problem? Solution with semaphores and mutex?
242. What is the bounded-buffer problem?
243. What is a race condition? Give an example.
244. What is a data race vs a race condition?
245. What is a critical section? What are the properties of a good solution (mutual exclusion, progress, bounded waiting)?
246. What is Peterson's algorithm? Does it work on modern CPUs with reordering?
247. What is a memory barrier? Why do multi-core systems need them?
248. What is the ABA problem?
249. What is an atomic read-modify-write?
250. What is thread safety? What is reentrancy? What makes `printf` or `malloc` unsafe?
251. What is a deadlock caused by an ISR?
252. What is a deadlock caused by `vTaskDelay` inside a critical section?
253. How do you diagnose a system that hangs (all tasks blocked)?
254. How do you diagnose a task that never runs (starvation)?
255. What is a heisenbug? Why are concurrency bugs hard to reproduce?
256. What tools help find concurrency bugs (trace tools, static analysis, thread sanitizers)?

## Q11. Interrupts and RTOS
257. How do interrupts interact with an RTOS?
258. What is the difference between an ISR and a task? What is the difference in priority?
259. Why should ISRs be short?
260. What is deferred interrupt processing? What are the top-half and bottom-half?
261. How does an ISR signal a task (semaphore, queue, notification)?
262. What are the `FromISR` APIs? Why are they separate?
263. What is `portYIELD_FROM_ISR`? What does `xHigherPriorityTaskWoken` mean?
264. What happens if you forget `portYIELD_FROM_ISR`?
265. What happens if you call a normal (non-ISR) API from an ISR?
266. What is `configMAX_SYSCALL_INTERRUPT_PRIORITY` (`configMAX_API_CALL_INTERRUPT_PRIORITY`)?
267. What happens if an ISR with a priority higher than the max syscall priority calls an RTOS API?
268. What are the "zero-latency" interrupts in FreeRTOS?
269. How does the kernel mask interrupts on Cortex-M (BASEPRI vs PRIMASK)?
270. Why does FreeRTOS use BASEPRI on Cortex-M3/M4?
271. What is the Cortex-M NVIC priority numbering vs FreeRTOS task priority numbering?
272. What are `configPRIO_BITS`, `configLIBRARY_LOWEST_INTERRUPT_PRIORITY`, and `configKERNEL_INTERRUPT_PRIORITY`?
273. Why must NVIC priority grouping be set to 4 bits preemption (`NVIC_PRIORITYGROUP_4`) for FreeRTOS?
274. What is the priority of SysTick and PendSV in FreeRTOS?
275. What is interrupt nesting? Is it supported?
276. What is interrupt latency? What affects it in an RTOS (critical sections)?
277. What is the effect of long critical sections on interrupt response?
278. How do you handle a UART receive interrupt with an RTOS?
279. How do you handle a DMA transfer complete with an RTOS?
280. How do you handle a GPIO interrupt with an RTOS (debounce, notify task)?
281. Can an ISR block? Can an ISR wait on a queue?
282. Can an ISR allocate memory?
283. Can an ISR use `printf`?
284. How do you timestamp an event in an ISR for a task?
285. What is the role of the interrupt controller in context switching?
286. How do you ensure an ISR is not delaying the scheduler tick?
287. What is the relationship between ISR priority and task priority?

## Q12. Memory Management in RTOS
288. Why is dynamic memory allocation problematic in embedded RTOS systems?
289. What are the FreeRTOS heap implementations (heap_1 to heap_5)? Differences?
290. Which heap scheme allows free? Which supports coalescing? Which supports multiple memory regions?
291. What is heap fragmentation? How do you avoid it?
292. What is a memory pool (fixed-block allocator)? Advantages over `malloc`?
293. What is static allocation of RTOS objects? Why use it (`xTaskCreateStatic`, `xQueueCreateStatic`)?
294. What does `configSUPPORT_STATIC_ALLOCATION` and `configSUPPORT_DYNAMIC_ALLOCATION` do?
295. What is the malloc-failed hook? What should you do inside it?
296. How do you monitor heap usage (`xPortGetFreeHeapSize`, `xPortGetMinimumEverFreeHeapSize`)?
297. Is `malloc` thread-safe? How does newlib handle locking in an RTOS (`__malloc_lock`)?
298. What happens if two tasks call `malloc` at the same time without locks?
299. Where do task stacks come from?
300. How do you place stacks in specific memory (CCM, external RAM)?
301. How do you detect memory leaks in an RTOS application?
302. What is the effect of the C++ `new` on an RTOS system?
303. What is the difference between task stack and heap?
304. What is the MPU's role in memory protection for tasks?
305. How do you align buffers for DMA with an RTOS?
306. How do you size the heap (`configTOTAL_HEAP_SIZE`)?
307. What happens when the heap runs out while creating a queue or task?
308. What are the risks of `alloca` and large local arrays in tasks?
309. How do you avoid memory corruption between tasks?

## Q13. Kernel Internals
310. What data structures does an RTOS kernel use (ready lists, delayed lists, event lists)?
311. How is the ready list organized (one list per priority)?
312. How does the kernel find the highest-priority ready task quickly?
313. What is a delayed task list and how is it processed on each tick?
314. What is an event list? How are tasks blocked on an object ordered?
315. How does the kernel handle tick counter overflow (two delayed lists)?
316. What is the role of `pxCurrentTCB`?
317. What happens in `vTaskStartScheduler`?
318. What is the kernel startup sequence?
319. What is the port layer? What functions must a port implement?
320. What is `FreeRTOSConfig.h`? List important options.
321. What are kernel hooks (idle, tick, malloc failed, stack overflow)?
322. What is `configASSERT`? Why is it important?
323. How does the kernel implement priority inheritance?
324. How does the kernel implement critical sections on single-core and multi-core?
325. How is a queue implemented internally (circular buffer, wait lists)?
326. How is a semaphore implemented (queue of length 1 with zero-size items)?
327. How is a software timer implemented (timer task, command queue, sorted list)?
328. How is an event group implemented?
329. How does the kernel handle tick suppression in tickless idle?
330. How is the kernel-aware debugging feature implemented?
331. How big is the kernel in code and RAM?
332. What is the difference between kernel mode and user mode in an MPU-based RTOS?
333. How would you implement a minimal RTOS kernel on Cortex-M3?

## Q14. FreeRTOS Specific
334. What is FreeRTOS? Who owns it? What is its license?
335. What are the main FreeRTOS APIs for tasks, queues, semaphores, timers, event groups?
336. What is the difference between `xTaskCreate`, `vTaskDelete`, `vTaskDelay`, `vTaskDelayUntil`, `vTaskSuspend`, `vTaskResume`?
337. What are `xQueueCreate`, `xQueueSend`, `xQueueReceive`, `xQueueSendFromISR`, `xQueueReceiveFromISR`?
338. What are `xSemaphoreCreateBinary`, `xSemaphoreCreateCounting`, `xSemaphoreCreateMutex`, `xSemaphoreCreateRecursiveMutex`?
339. What are `xSemaphoreTake`, `xSemaphoreGive`, `xSemaphoreGiveFromISR`, `xSemaphoreTakeFromISR`?
340. What are `xTaskNotify`, `xTaskNotifyGive`, `ulTaskNotifyTake`, `xTaskNotifyWait`?
341. What are `xEventGroupSetBits`, `xEventGroupWaitBits`, `xEventGroupClearBits`?
342. What are `xTimerCreate`, `xTimerStart`, `xTimerStop`, `xTimerReset`, `xTimerChangePeriod`?
343. What is `portMAX_DELAY`? What does it mean when `INCLUDE_vTaskSuspend` is 0?
344. What are `pdTRUE`, `pdFALSE`, `pdPASS`, `pdFAIL`, `errQUEUE_FULL`?
345. What are `configUSE_PREEMPTION`, `configUSE_TIME_SLICING`, `configUSE_IDLE_HOOK`, `configUSE_TICK_HOOK`, `configUSE_MUTEXES`, `configUSE_RECURSIVE_MUTEXES`, `configUSE_COUNTING_SEMAPHORES`?
346. What are `configTICK_RATE_HZ`, `configMAX_PRIORITIES`, `configMINIMAL_STACK_SIZE`, `configTOTAL_HEAP_SIZE`?
347. What is `configCHECK_FOR_STACK_OVERFLOW`?
348. What is `configUSE_TRACE_FACILITY` and `configGENERATE_RUN_TIME_STATS`?
349. What is `configUSE_TICKLESS_IDLE`?
350. What is the difference between `taskENTER_CRITICAL` and `taskENTER_CRITICAL_FROM_ISR`?
351. What is `vTaskSuspendAll` and `xTaskResumeAll`?
352. What is the FreeRTOS MPU port?
353. What is the FreeRTOS SMP version?
354. What are the FreeRTOS+ components (TCP, CLI, FAT)?
355. What is the difference between FreeRTOS and CMSIS-RTOS v2 wrapper (osThreadNew etc.)?
356. How do you use FreeRTOS with STM32CubeMX?
357. How do you configure FreeRTOS on Cortex-M3 (priorities, handlers mapping: SVC, PendSV, SysTick)?
358. How do you resolve the HAL tick vs RTOS tick conflict (use another timer for HAL)?
359. How do you debug FreeRTOS (task list, queue registry, trace)?
360. What is the queue registry (`vQueueAddToRegistry`)?
361. What is the stack overflow hook? What can you do in it?
362. What is `uxTaskGetNumberOfTasks`, `vTaskGetInfo`, `uxTaskGetSystemState`?
363. What is the difference between `vTaskPrioritySet` and priority inheritance?
364. What is the difference between `xTaskGetTickCount` and `xTaskGetTickCountFromISR`?
365. What happens when `xQueueSend` is called from the timer callback with a block time?
366. What is the FreeRTOS naming convention (prefix letters for types and modules)?

## Q15. Other RTOS and Comparison
367. What are the features of Zephyr (devicetree, Kconfig, west, threads, work queues)?
368. What is Azure RTOS ThreadX? What is its architecture?
369. What is Keil RTX / CMSIS-RTX?
370. What is uC/OS-II vs uC/OS-III?
371. What is embOS, RIOT, NuttX, Mbed OS, RT-Thread?
372. What is VxWorks and QNX? Where are they used?
373. What is Linux PREEMPT_RT? How does it differ from an MCU RTOS?
374. What is the difference between Linux and an RTOS for real-time tasks?
375. What is the difference between bare-metal, RTOS, and embedded Linux?
376. What is the difference between FreeRTOS and Zephyr?
377. What is the difference between FreeRTOS and ThreadX?
378. What is the difference between a commercial and an open-source RTOS in terms of certification?
379. What is a safety-certified RTOS (SafeRTOS, certified ThreadX, QNX for Safety)?
380. What is ARINC 653 (partitioning)?
381. What is AUTOSAR OS? How is it different from FreeRTOS?
382. What is OSEK/VDX OS?

## Q16. CMSIS-RTOS API
383. What is CMSIS-RTOS? What are v1 and v2?
384. What are `osKernelInitialize`, `osKernelStart`, `osThreadNew`, `osDelay`, `osDelayUntil`?
385. What are `osMutexNew`, `osSemaphoreNew`, `osMessageQueueNew`, `osEventFlagsNew`, `osTimerNew`, `osMemoryPoolNew`?
386. What is the priority mapping in CMSIS-RTOS (osPriorityNormal, etc.)?
387. What are the advantages and limitations of the CMSIS-RTOS wrapper?
388. How do you use CMSIS-RTOS with STM32CubeMX-generated code?
389. What are the differences between `osMessageQueue` and FreeRTOS queues?
390. What is `osThreadFlags`?

## Q17. Design Patterns and Architecture
391. How do you decide which tasks to create in a system with sensors, display, and communication?
392. How do you assign priorities among tasks (by deadline, by criticality)?
393. What is the active object pattern?
394. What is the gatekeeper task pattern?
395. What is the command-response pattern between tasks?
396. What is the sensor-processing-actuator pipeline design?
397. What is a supervisor (watchdog) task?
398. What is a logging task? How do you make `printf` thread-safe?
399. How do you share an SPI or I2C bus among tasks?
400. How do you design a driver for use with an RTOS (blocking vs non-blocking)?
401. How do you design a UART driver with ISR, queue, and task?
402. How do you design a state machine inside a task?
403. How do you decouple modules with queues and events?
404. How do you avoid global variables in an RTOS application?
405. How do you structure the project (HAL, drivers, middleware, application)?
406. How do you make code testable (mocking RTOS APIs)?
407. How do you handle errors and faults at task level?
408. How do you design for low power with an RTOS?
409. How do you design an OTA update process with an RTOS?
410. How do you design the communication stack (CAN, TCP/IP) tasks and priorities?
411. How do you handle a high-rate data stream (ADC with DMA) without losing samples?
412. How do you design priorities for a motor control system (control loop, comms, UI)?
413. How do you design a data logger with an RTOS?

## Q18. Peripherals and Drivers with RTOS
414. How do you use UART with an RTOS (interrupt, DMA, ring buffer, queue)?
415. How do you receive variable-length data with UART DMA idle-line detection and an RTOS?
416. How do you share SPI/I2C among tasks (mutex)?
417. How do you use DMA completion callbacks with semaphores or notifications?
418. How do you use ADC with DMA and process data in a task?
419. How do you trigger a task from a timer interrupt?
420. How do you debounce a button using an RTOS timer?
421. How do you use lwIP with an RTOS?
422. How do you use FatFs with an RTOS (reentrancy, locks)?
423. How do you use USB stacks with an RTOS?
424. How do you use LVGL or TouchGFX with an RTOS?
425. What is the effect of blocking driver calls on task responsiveness?
426. How do you avoid busy-waiting in drivers?
427. How do you handle timeouts in drivers (queue/semaphore timeouts)?
428. Why is `HAL_Delay` problematic inside an RTOS?
429. How do you make HAL drivers thread-safe?
430. How do you handle peripheral errors in a task context?

## Q19. Low Power and RTOS
431. What is tickless idle? How does it save power?
432. How does the idle task enter low-power mode (WFI)?
433. How do you wake up from sleep and correct the tick count?
434. What is the role of the idle hook in power saving?
435. What are the problems of using SysTick as a wake-up source in deep sleep?
436. How do you use LPTIM or RTC as the tick source in tickless mode?
437. How do you choose a sleep mode based on the expected idle time?
438. What happens to peripherals and DMA when the CPU sleeps?
439. How do you avoid waking up too often?
440. How do you coordinate peripheral power states with tasks?
441. What is the effect of a debugger on low-power RTOS operation?

## Q20. Multi-Core, MPU, Security, Safety
442. What is SMP vs AMP?
443. How do you communicate between cores (mailbox, shared memory, RPMsg)?
444. What are inter-core spinlocks?
445. What is cache coherency and how does it affect RTOS shared data and DMA?
446. How does the MPU help in an RTOS (task isolation, stack guard)?
447. What are privileged and unprivileged tasks?
448. What is the system-call mechanism (SVC) for unprivileged tasks?
449. What is TrustZone? How do secure and non-secure RTOS interact?
450. What is secure boot with an RTOS?
451. How do you protect an RTOS application from stack smashing?
452. What is a safety-critical RTOS requirement (IEC 61508, ISO 26262, DO-178C, IEC 62304)?
453. What is freedom from interference?
454. How do you integrate a watchdog with multiple tasks?
455. How do you monitor task heartbeats and deadlines?
456. How do you avoid dynamic memory in safety-critical systems?
457. What is MISRA C's relation to RTOS code?
458. What is fault containment?
459. What is mixed-criticality scheduling?

## Q21. Profiling, Tracing, Debugging
460. How do you measure CPU load of each task?
461. How do you measure context switch time and interrupt latency?
462. What are SEGGER SystemView and Percepio Tracealyzer? What do they show?
463. How do you measure jitter?
464. How do you use a GPIO toggle and logic analyzer to measure task timing?
465. How do you use the DWT cycle counter in an RTOS?
466. How do you view tasks in the debugger (RTOS-aware debugging)?
467. How do you debug a task stuck in the Blocked state?
468. How do you debug a deadlock?
469. How do you debug a stack overflow?
470. How do you debug a HardFault in an RTOS (which stack, which task)?
471. How do you debug priority inversion?
472. How do you debug a task that starves?
473. How do you debug a queue that is always full?
474. How do you debug random crashes (memory corruption)?
475. How do you capture the last task states before a crash?
476. What is the role of `configASSERT` in debugging?
477. How do you use run-time stats and trace hooks?
478. How do you test an RTOS application (unit tests, HIL, simulators like QEMU and Renode)?
479. What static analysis tools help in RTOS code?

## Q22. Corner Cases and Pitfalls
480. What happens if the scheduler is never started?
481. What happens if `vTaskStartScheduler` returns (insufficient heap for idle task)?
482. What happens if a task function returns without deleting itself?
483. What happens if a task stack is too small? Is overflow always detected?
484. What happens if stack overflow checking method 1 misses an overflow that wrote beyond the check area?
485. What happens if two tasks have the same priority and neither blocks (time slicing)?
486. What happens if a high-priority task never blocks (starvation of lower tasks and the idle task)?
487. What happens if the idle task is starved (no memory freed, no sleep)?
488. What happens if you call `vTaskDelay(0)`? Is it the same as `taskYIELD()`?
489. What happens if you call `xQueueReceive` with `portMAX_DELAY` in a task that must also be able to respond to other events?
490. What happens if a queue is created in a task and passed to another before it exists (race at startup)?
491. What happens if a task uses a semaphore before it is created (NULL handle)?
492. What happens if an ISR gives a semaphore before the scheduler starts?
493. What happens if an ISR fires before the RTOS objects are created?
494. What happens if you take a mutex in an ISR?
495. What happens if you give a mutex from a task that does not hold it?
496. What happens if you delete a task while it holds a mutex?
497. What happens if you delete a queue while tasks are blocked on it?
498. What happens if a mutex is taken recursively with a non-recursive mutex?
499. What happens if a software timer callback blocks or calls a long-running function?
500. What happens if the timer command queue is full?
501. What happens if you call a blocking API inside a critical section?
502. What happens if you call `vTaskDelay` while the scheduler is suspended?
503. What happens if the tick interrupt priority is higher than `configMAX_SYSCALL_INTERRUPT_PRIORITY`?
504. What happens if PendSV priority is not the lowest?
505. What happens if NVIC priority grouping is not set to 4 preemption bits?
506. What happens if a HAL tick timer and the RTOS tick share the same SysTick?
507. What happens if `HAL_Delay` is called from an ISR with lower priority than SysTick?
508. What happens if `printf` is called from multiple tasks and ISRs without protection?
509. What happens if `malloc` is called concurrently without locking?
510. What happens if you pass the address of a local variable to a task or queue and the creating function returns?
511. What happens if a task notification is sent twice before being received?
512. What happens if an event group bit is set and cleared before the waiting task runs?
513. What happens if the tick counter wraps while a task is delayed?
514. What happens if the CPU is overloaded (deadlines missed, queues overflow)?
515. What happens if a queue item size is mismatched between sender and receiver?
516. What happens if FPU is used in a task but the FPU port or context saving is not enabled?
517. What happens if a task uses floating-point and the port saves only integer context?
518. What happens if the stack alignment is not 8 bytes?
519. What happens when the debugger halts the CPU while tasks and watchdog are running?
520. What happens if you enter sleep mode directly from a task instead of from the idle task (tickless)?
521. What happens if interrupts are disabled for a long time (tick lost, missed deadlines)?
522. What happens if a lower-priority task holds a resource needed by a higher-priority task (inversion)?
523. What happens if two tasks wait on the same binary semaphore (which one wakes first)?
524. What happens if a task changes its own priority while holding a mutex (inheritance interplay)?
525. What happens if a notification value is used as both a counter and a flag mask?
526. What happens with `xSemaphoreGive` on a counting semaphore at its maximum count?
527. What happens if RTOS objects are created inside ISRs?
528. What happens when the idle hook blocks?
529. What happens when the tick hook performs heavy work?
530. What happens to timers and delays when the system tick source is stopped (Stop mode)?
531. What happens with the RTOS in a bootloader-to-application jump (VTOR, interrupts, SysTick state)?

## Q23. Scenario-Based Questions
532. Design a system with a sensor-reading task (1 kHz), a processing task, and a UART logging task. How do you set priorities and communication?
533. Your system occasionally misses a 1 ms deadline. How do you investigate?
534. A low-priority logging task blocks a high-priority control task. What is happening and how do you fix it?
535. The system hangs after several hours. How do you find the cause?
536. A task's stack overflow is suspected only in the field. How do you detect and log it?
537. Your UART ISR receives data faster than the task can process it. How do you redesign?
538. Your RTOS crashes only when an interrupt occurs during a specific operation. What do you check?
539. How do you ensure an ISR to task notification does not lose events (counting semaphore, queue, notification count)?
540. How do you share an I2C bus between sensor and display tasks safely?
541. How do you implement a safe shutdown on power failure with RTOS tasks running?
542. How do you implement a watchdog scheme where every task must check in?
543. How do you update firmware over the air while tasks are running?
544. How do you debug a HardFault that only occurs when a particular task runs?
545. How do you reduce RAM usage of an RTOS application?
546. How do you reduce power consumption in an RTOS-based IoT sensor node?
547. How do you design a system for a button, LCD, motor control, and CAN communication?
548. Which tasks would you create for a BMS (battery monitoring, protection, communication, logging)?
549. How would you port an RTOS to a new Cortex-M3 board?
550. How would you implement your own simple scheduler with PendSV?
551. How do you handle a producer faster than the consumer on a queue?
552. How do you avoid priority inversion in a design where a high-priority task and a low-priority task share an SPI bus?
553. How do you measure that your RTOS design meets the deadlines?
554. How do you decide between a queue and a task notification for ISR-to-task data?
555. What would you do if the RTOS heap is exhausted at runtime?

## Q24. Coding Problems
556. Write a program with two tasks blinking two LEDs at different rates.
557. Write a producer-consumer program using a queue.
558. Write a program where an ISR gives a binary semaphore to unblock a task.
559. Write a program protecting a shared UART with a mutex.
560. Write a program demonstrating priority inversion and its fix.
561. Write a program that creates a deadlock and then fix it.
562. Write a periodic task using `vTaskDelayUntil`.
563. Write a task using task notifications to receive a count from an ISR.
564. Write a software timer that toggles an LED.
565. Write a program using event groups to wait for multiple conditions.
566. Write a UART command-line task with a queue fed by an ISR.
567. Write a program that measures stack high-water marks of all tasks.
568. Write a stack-overflow hook that logs and resets.
569. Write a minimal round-robin scheduler using SysTick and PendSV (Cortex-M3).
570. Write a priority-based scheduler with a bitmap.
571. Write a context switch routine in ARM assembly.
572. Write a simple mutex and semaphore for a toy RTOS.
573. Write a memory-pool allocator suitable for use in tasks.
574. Write a thread-safe ring buffer with ISR producers.
575. Write a task that reads ADC DMA buffers using half/full callbacks with notifications.

## Q25. Rapid-Fire (Short Answer)
576. Is a higher priority number a higher priority in FreeRTOS? In the Cortex-M NVIC?
577. Which interrupt does FreeRTOS use for context switching on Cortex-M?
578. Can a mutex be used in an ISR?
579. Can a binary semaphore be given from an ISR?
580. Does a mutex support priority inheritance? Does a binary semaphore?
581. What is the default tick rate in many FreeRTOS configurations (1000 Hz)?
582. What is the lowest task priority in FreeRTOS (0, the idle task)?
583. What does `portMAX_DELAY` do?
584. Which FreeRTOS heap scheme never frees memory (heap_1)?
585. Which task runs when no other task is ready (idle task)?
586. Is `vTaskDelay` blocking? Is it a busy wait?
587. Is `printf` thread-safe by default?
588. Is `malloc` thread-safe by default?
589. Does FreeRTOS use time slicing by default?
590. How many bits does a FreeRTOS event group have (24 or 8 depending on tick width)?
591. What is the minimum stack size of an RTOS task (depends on port and usage)?
592. Is the idle task allowed to block?
593. Is a software timer callback run in an ISR?
594. What does `xHigherPriorityTaskWoken` indicate?
595. Is the RTOS tick the same as the hardware timer?
596. Can a task call `vTaskDelete(NULL)`?
597. What stack does the ISR use on Cortex-M with RTOS (MSP)?
598. What stack does a task use (PSP)?
599. Can a task run in unprivileged mode?
600. What is the context switch interrupt priority (lowest)?

---

## Suggested Learning Order
1. Fundamentals, Real-Time Concepts, Tasks, Scheduling
2. Context Switching, Time Management
3. Inter-Task Communication, Synchronization
4. Priority Problems, Deadlock and Concurrency Hazards
5. Interrupts and RTOS, Memory Management
6. FreeRTOS in detail, Kernel Internals
7. Design Patterns, Drivers with RTOS, Low Power
8. Analysis, Safety, Debugging, Projects
9. Interview Questions: sections Q1 to Q25 (basics, scheduling, IPC, priority inversion, deadlock, interrupts, memory, kernel internals, FreeRTOS, corner cases, scenarios, coding, rapid-fire)
