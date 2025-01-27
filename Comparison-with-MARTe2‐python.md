UKAEA [MARTe2-python](https://github.com/ukaea/MARTe2-python) project has a similar scope and goals of MARTe2CUE, for this reason I think a comparison could be interesting.

## Objectives

Below a summary of shared similarities:
 - The end goal of both projects is to generate MARTe2 Configuration files, minor differences:
    - `MARTe2CUE` generates `JSON` config files
    - `MARTe2-python` generates `MARTe` config files
 - Both implements definition of many MARTe configuration objects, differences:
    - `MARTe2CUE` implements more strict validation rules (e.g. `IOGAM` InputSignals byte size must match OutputSignals and more)
    - `MARTe2-python` less rules means more flexibility (e.g. defining signal in the GAM only is consider bad practice in `MARTe2CUE` but not in `MARTe2-python`)
 - Both offer the possibility of using the power of the programming language to generate configuration more easily, diferrences:
    - `python` is very popular and known, not many knows `cue`
    - `cue` has less procedural features then `python` 
    - `cue` has more data definition features then `python`

Differences:
 - `MARTe2CUE` has a (basic) project management tools
 - `MARTe2-python` has a simulation feature giving the opportunity to replace datasources with simulation files
 - `MARTe2CUE` syntax is quite similar with MARTe configuration file and it can be very compact
 - `MARTe2-python` could leverage on all python eco-system

## Examples

To visualize similarities and differences I implemented a couple of examples from `MARTe2-python` in `MARTe2CUE`

### Time Logger
This first example, simply log the time at a given frequency (500Hz) and it uses simply a `LinuxTimer` and a `LoggerDataSource`

#### Python

The python code from the [`MARTe2-python`](https://github.com/ukaea/MARTe2-python/blob/main/examples/timer_logger.py) is the following
```python
from martepy.marte2 import (
    MARTe2Application,
    MARTe2RealTimeThread,
    MARTe2RealTimeState,
    MARTe2GAMScheduler
)

from martepy.marte2.gams import (
    IOGAM
)

from martepy.marte2.datasources import (
    LinuxTimer,
    LoggerDataSource,
    TimingDataSource
)
from martepy.marte2.objects.referencecontainer import MARTe2ReferenceContainer

CPU_OFFSET_FROM_ONE = 0  # 0 to start at cpu 1
def cpu_thread_gen(x):
    ''' Generate a cpu core to used based on thread number x and pre-defined offset from core 1. '''
    return str(hex(2 ** (x + CPU_OFFSET_FROM_ONE)))

app = MARTe2Application()

app.add(additional_datasources = [
    TimingDataSource(configuration_name = '+Timings'),
])

app.add(additional_datasources = [
    LinuxTimer(
        configuration_name = '+Timer',
        cpu_mask = int(cpu_thread_gen(1), 16),
        sleep_nature = 'Busy',
        execution_mode = 'RealTimeThread',
        output_signals = [
            ('Counter', {'MARTeConfig':{'Type':'uint32' }}),
            ('Time',    {'MARTeConfig':{'Type':'uint32' }}),
        ],
    )
])

app.add(additional_datasources = [
    LoggerDataSource(configuration_name = '+LoggerDataSource'),
])

functions = []

functions += [IOGAM(
    configuration_name = '+GAMDisplay',
    input_signals = [
        ('Time', {'MARTeConfig': {'DataSource': 'Timer', 'Type': 'uint32', 'Frequency': str(500)}}),
    ],
    output_signals = [
        ('DTime', {'MARTeConfig': {'DataSource': 'LoggerDataSource', 'Alias': 'DTime', 'Type': 'uint32'}}),
    ],
)]

app.add(functions = functions)

app.add(states = [
    MARTe2RealTimeState(
        configuration_name = '+Running',
        threads = MARTe2ReferenceContainer("Threads", objects=[
            MARTe2RealTimeThread(
                configuration_name = '+Thread0',
                cpu_mask = int(cpu_thread_gen(1), 16),
                functions = functions,
            ),
        ]),
    ),
])

app.add(internals = [
    MARTe2GAMScheduler(
        configuration_name = '+Scheduler',
        timing_datasource_name = 'Timings',
        class_name = 'GAMScheduler',
    ),
])

full_config_string = app.writeToConfig() + '\n'
with open("timer_logger_example.cfg", "w") as text_file:
    print(full_config_string, file=text_file)
```
The code is around 85 lines of code and  it has quite a procedural style where each elements is defined when is needed by the logic of the application

#### CUE

Below the `CUE` code of the [MARTe2CUE](https://github.com/MARTe-Community/MARTe2CUE/blob/main/examples/3.TimerLogger/source/timerlogger.cue) examples 

```cue
package timerlogger

import (
	"marte.org/MARTe"
	"marte.org/MARTe/components"
)

RTApp: MARTe.#RealTimeApplication & {
	Data: {
		#default: Logger
		Timings:  MARTe.#TimingDataSource
		Timer: components.#LinuxTimer & {
			CPUMask:     0x1
			SleepNature: "Busy"
			Signals: Time: MARTe.#uint32
		}
		Logger: components.#LoggerDataSource & {
			Signals: DTime: MARTe.#uint32
		}
	}
	Functions: {
		GAMDisplay: components.#IOGAM & {
			InputSignals: Time: {
				#datasource: Data.Timer
				Frequency:   500
			}
			OutputSignals: DTime: #datasource: Data.Logger
		}
	}
	States: {
		Running: Threads: Thread0: {
			CPUs: 0x1
			Functions: [RTApp.Functions.GAMDisplay.#id]
		}
	}
	Scheduler: MARTe.#GAMScheduler & {
		#source: Data.Timings
	}
}
```
The code takes only 39 lines but it does not use the same procedural style, in the next example I tried to match the same style.

