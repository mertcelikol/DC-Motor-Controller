╔═══════════════════════════════════════════════════════════════════════════════════════════════════╗
║           INDUSTRIAL DC MOTOR CONTROLLER - FREERTOS TASK SUMMARY                                  ║
╚═══════════════════════════════════════════════════════════════════════════════════════════════════╝

┌───────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                  TASK OVERVIEW                                                     │
├────────────┬──────────┬─────────────┬──────────────────────────────────────────────────────────────┤
│ TASK NAME  │ PRIORITY │ PERIOD      │ PRIMARY RESPONSIBILITIES                                     │
├────────────┼──────────┼─────────────┼──────────────────────────────────────────────────────────────┤
│            │          │             │                                                              │
│ Motor      │    5     │ 0.1-1ms     │ • Read encoder speed                                         │
│ Control    │ HIGHEST  │ (1-10kHz)   │ • Read current & voltage (ADC)                               │
│ Task       │          │             │ • Calculate speed error                                      │
│            │          │             │ • Execute PID controller                                     │
│            │          │             │ • Update PWM output                                          │
│            │          │             │ • Fast protection checks                                     │
│            │          │             │                                                              │
├────────────┼──────────┼─────────────┼──────────────────────────────────────────────────────────────┤
│            │          │             │                                                              │
│ Safety     │    4     │ 10ms        │ • Monitor hardware faults                                    │
│ Monitor    │   HIGH   │ (100Hz)     │ • Check temperatures                                         │
│ Task       │          │             │ • Motor thermal model (I²t)                                  │
│            │          │             │ • Encoder health check                                       │
│            │          │             │ • E-Stop & interlock monitoring                              │
│            │          │             │ • Fault state machine                                        │
│            │          │             │ • Fault logging to EEPROM                                    │
│            │          │             │                                                              │
├────────────┼──────────┼─────────────┼──────────────────────────────────────────────────────────────┤
│            │          │             │                                                              │
│ Communi-   │    3     │ 100ms +     │ • Handle Modbus/CANopen/EtherCAT                             │
│ cation     │  MEDIUM  │ Event-driven│ • Parse incoming commands                                    │
│ Task       │   HIGH   │             │ • Process register read/write                                │
│            │          │             │ • Communication timeout monitoring                           │
│            │          │             │ • Send status responses                                      │
│            │          │             │ • Parameter management (EEPROM)                              │
│            │          │             │                                                              │
├────────────┼──────────┼─────────────┼──────────────────────────────────────────────────────────────┤
│            │          │             │                                                              │
│ Diagnostics│    2     │ 1000ms      │ • Calculate uptime & statistics                              │
│ Task       │  MEDIUM  │ (1Hz)       │ • Performance monitoring                                     │
│            │   LOW    │             │ • Health metrics collection                                  │
│            │          │             │ • Predictive maintenance                                     │
│            │          │             │ • Black box recorder                                         │
│            │          │             │ • Update status LEDs                                         │
│            │          │             │                                                              │
├────────────┼──────────┼─────────────┼──────────────────────────────────────────────────────────────┤
│            │          │             │                                                              │
│ User       │    1     │ 100ms       │ • Update LCD/OLED display                                    │
│ Interface  │   LOW    │ (10Hz)      │ • Read buttons & rotary encoder                              │
│ Task       │          │             │ • Menu navigation                                            │
│            │          │             │ • Process local commands (START/STOP)                        │
│            │          │             │ • Display status & parameters                                │
│            │          │             │                                                              │
├────────────┼──────────┼─────────────┼──────────────────────────────────────────────────────────────┤
│            │          │             │                                                              │
│ IDLE Task  │    0     │ Always      │ • Runs when no other task ready                              │
│ (FreeRTOS) │  LOWEST  │ available   │ • CPU utilization measurement                                │
│            │          │             │ • Low-power sleep modes (optional)                           │
│            │          │             │                                                              │
└────────────┴──────────┴─────────────┴──────────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────────────────────────────────────────────┐
│                            DATA FLOW BETWEEN TASKS                                                 │
├───────────────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                                    │
│                                    ┌──────────────────┐                                           │
│                                    │ Communication    │                                           │
│                                    │ Task             │                                           │
│                                    │ (Modbus/CANopen) │                                           │
│                                    └────────┬─────────┘                                           │
│                                             │                                                      │
│                                    Commands │ (Queue)                                              │
│                                             ▼                                                      │
│   ┌─────────────────┐            ┌──────────────────┐            ┌──────────────────┐           │
│   │ User Interface  │  Commands  │  Motor Control   │   Status   │ Safety Monitor   │           │
│   │ Task            │──Queue────►│  Task            │◄──Mutex────│ Task             │           │
│   │ (Display/Buttons│            │  (PID + PWM)     │            │ (Faults/Thermal) │           │
│   └─────────────────┘            └────────┬─────────┘            └────────┬─────────┘           │
│            │                               │                                │                     │
│            │                       Status  │ (Mutex)                Faults  │ (Event Group)       │
│            │                               ▼                                ▼                     │
│            │                     ┌──────────────────┐            ┌──────────────────┐           │
│            │                     │ Diagnostics Task │            │  ALL TASKS       │           │
│            └────Read Status─────►│ (Logging/Stats)  │            │ (Fault Response) │           │
│                                  └──────────────────┘            └──────────────────┘           │
│                                                                                                    │
└───────────────────────────────────────────────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────────────────────────────────────────────┐
│                          INTER-TASK COMMUNICATION SUMMARY                                          │
├───────────────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                                    │
│  MECHANISM          │ NAME                    │ USED FOR                                          │
│  ──────────────────────────────────────────────────────────────────────────────────────────────  │
│                     │                         │                                                   │
│  QUEUE              │ command_queue           │ Send commands to Motor Control Task               │
│                     │                         │ (from Communication & UI tasks)                   │
│                     │                         │                                                   │
│  MUTEX              │ motor_status_mutex      │ Protect shared motor status data                  │
│                     │                         │ (speed, current, voltage, state)                  │
│                     │                         │                                                   │
│  EVENT GROUP        │ fault_event_group       │ Signal fault conditions to all tasks              │
│                     │                         │ (overcurrent, overvoltage, E-Stop, etc.)          │
│                     │                         │                                                   │
│  SEMAPHORE          │ adc_data_ready_sem      │ Signal ADC conversion complete                    │
│                     │                         │ (from ISR to Motor Control Task)                  │
│                     │                         │                                                   │
└───────────────────────────────────────────────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────────────────────────────────────────────┐
│                            TIMING DIAGRAM (1 SECOND VIEW)                                          │
├───────────────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                                    │
│  MotorControlTask (1kHz):    ████████████████████████████████████████████████████████████████    │
│                               ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑        │
│                               Every 1ms - 1000 executions per second                             │
│                               Execution: ~300µs each                                             │
│                                                                                                    │
│  SafetyMonitorTask (100Hz):  ██      ██      ██      ██      ██      ██      ██      ██         │
│                               ↑       ↑       ↑       ↑       ↑       ↑       ↑       ↑          │
│                               Every 10ms - 100 executions per second                             │
│                               Execution: ~500µs each                                             │
│                                                                                                    │
│  CommunicationTask (10Hz):   ██                ██                ██                ██            │
│                               ↑                                   ↑                               │
│                               Every 100ms - 10 executions per second                             │
│                               Plus event-driven when data arrives                                │
│                                                                                                    │
│  DiagnosticsTask (1Hz):      ██                                                                  │
│                               ↑                                                                   │
│                               Every 1000ms - Once per second                                      │
│                               Execution: ~1-2ms                                                   │
│                                                                                                    │
│  UserInterfaceTask (10Hz):   ██                ██                ██                ██            │
│                               ↑                 ↑                 ↑                 ↑              │
│                               Every 100ms - 10 executions per second                             │
│                               Execution: ~1-2ms                                                   │
│                                                                                                    │
│  Time:  0ms        100ms       200ms       300ms       400ms       500ms       600ms    ...1000ms│
│                                                                                                    │
│  HIGHEST PRIORITY TASK ALWAYS PREEMPTS LOWER PRIORITY TASKS                                      │
└───────────────────────────────────────────────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────────────────────────────────────────────┐
│                              CRITICAL INTERRUPTS (ISRs)                                            │
├───────────────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                                    │
│  ISR NAME                │ TRIGGER                    │ ACTION                                    │
│  ───────────────────────────────────────────────────────────────────────────────────────────────  │
│                          │                            │                                           │
│  TIM6_IRQHandler         │ Timer (1ms)                │ Notify MotorControlTask to run            │
│                          │                            │                                           │
│  DMA1_IRQHandler         │ ADC conversion complete    │ Signal ADC data ready                     │
│                          │                            │                                           │
│  EXTI_IRQHandler         │ E-Stop button pressed      │ IMMEDIATELY disable PWM                   │
│                          │ Motor driver fault pin     │ Set fault event bits                      │
│                          │                            │                                           │
│  USART_IRQHandler        │ Modbus byte received       │ Store in buffer, notify CommTask          │
│                          │                            │                                           │
│  TIM2_IRQHandler         │ Encoder overflow           │ Update multi-turn counter                 │
│                          │                            │                                           │
└───────────────────────────────────────────────────────────────────────────────────────────────────┘

╔═══════════════════════════════════════════════════════════════════════════════════════════════════╗
║                                    QUICK REFERENCE                                                 ║
╠═══════════════════════════════════════════════════════════════════════════════════════════════════╣
║                                                                                                   ║
║  WHO DOES WHAT:                                                                                   ║
║                                                                                                   ║
║  ✓ Real-time motor control (PID, PWM)          →  MotorControlTask      (Priority 5, 1kHz)       ║
║  ✓ Safety & fault monitoring                   →  SafetyMonitorTask     (Priority 4, 100Hz)      ║
║  ✓ External communication (Modbus/CAN)         →  CommunicationTask     (Priority 3, Event)      ║
║  ✓ Performance logging & LEDs                  →  DiagnosticsTask       (Priority 2, 1Hz)        ║
║  ✓ User interface (display, buttons)           →  UserInterfaceTask     (Priority 1, 10Hz)       ║
║                                                                                                    ║
║  MEMORY USAGE:                                                                                     ║
║  • Total Task Stacks: ~7.5 KB                                                                     ║
║  • FreeRTOS Heap: ~5 KB                                                                           ║
║  • Total RAM: ~24 KB (out of 128 KB available on STM32G4)                                        ║
║                                                                                                    ║
║  CPU UTILIZATION (typical):                                                                        ║
║  • MotorControlTask:    ~30%                                                                      ║
║  • SafetyMonitorTask:   ~5%                                                                       ║
║  • CommunicationTask:   ~10%                                                                      ║
║  • Other tasks:         ~5%                                                                       ║
║  • IDLE (available):    ~50%                                                                      ║
║                                                                                                    ║
╚═══════════════════════════════════════════════════════════════════════════════════════════════════╝



