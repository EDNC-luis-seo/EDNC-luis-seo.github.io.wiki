
# <a name="_toc_250015"></a>Introduction
레이저 고정 시스템은 레이저의 주파수를 광학 기준 공진기 또는 원자 전이와 같은 광학 주파수 기준
에 제어하고 일치시키는 데 널리 사용됩니다. 이러한 시스템은 고해상도 간섭 측정, 분광학, 시간 및
주파수 표준에 매우 중요합니다.

레이저와 기준 주파수가 같도록 강제하여 레이저를 고정하면 다음 두 가지 시나리오가 가능합니다.:

- 잠금 시스템은 레이저 주파수가 기준 주파수와 같아지도록 유도하며, 이를 주파수 안정화
라고 합니다.
- 잠금 시스템은 기준 주파수가 레이저 주파수를 따르도록 강제하며, 이를 주파수 추적이라고 합
니다.


주파수 안정화 또는 주파수 추적에 사용되든, Moku:Pro Laser Lock Box는 고성능, 고이득 레이저 잠
금 시스템을 지원하도록 설계되었습니다. 고급 설정, 획득 및 진단 기능을 제공하여 레이저 잠금 시
스템을 더 쉽고 빠르게 설정하고 특성화할 수 있습니다.

# <a name="_toc_250014"></a>User Interface
주요 사용자 인터페이스는 상단 및 하단 화면 섹션으로 나뉩니다. 상단 사용자 인터페이스는 레이저
잠금 상자의 처리 체인과 주요 컨트롤을 표시합니다.

![](Aspose.Words.fb1d137f-ec18-4dcb-b31e-9c68839a6377.007.jpeg)

하단 절반은 잠금 단계, 오실로스코프 및 데이터 로거의 세 가지 파라미터 제어 패널 중 하나를
표시하도록 쉽게 설정할 수 있습니다.

![](Aspose.Words.fb1d137f-ec18-4dcb-b31e-9c68839a6377.008.jpeg)

|ID|Description|
|:---|:---|
|1|Locking stages|
|2|Oscilloscope|
|3|Data Logger|


# <a name="_toc_250013"></a>Main Menu
주 메뉴는 다음을 눌러 액세스할 수 있습니다. ![](Aspose.Words.fb1d137f-ec18-4dcb-b31e-9c68839a6377.012.png) 아이콘을 사용하여 다음을 수행할 수 있습니다.

![](Aspose.Words.fb1d137f-ec18-4dcb-b31e-9c68839a6377.013.png)

# <a name="_toc_250011"></a>Upper User Interface
![](Aspose.Words.fb1d137f-ec18-4dcb-b31e-9c68839a6377.015.jpeg)

|ID|Description|ID|Description|
|:---|:---|:---|:---|
|1|Main menu	|8|	Configure demodulation modes|
|2a-c  |  Tap to drop oscilloscope probe points to examine signals along the processing chain|9a|Turn output 1 on/off|
|3|Tap to configure the digital filter	|9b|	Turn output 2 on/off|
|4a|	Tap to configure fast PID controller	|9c|	Configure output 3 gain|
|4b|	Tap to configure slow PID controller	|10|	Configure local oscillator demodulation|
|5a|	Connect fast PID chain to output	|11|	Configure modulation frequency,amplitude and output channel|
|5b|	Connect slow PID chain to output	|12|	Configure scan frequency, shape,amplitude and output channel|
|6a|	Apply output offset to fast PID chain |||
|6b|	Apply output offset to slow PID chain |||
|7a|	Output limiter on fast PID chain|||
|7b|	Output limiter on slow PID chain|||



## <a name="_toc_250010"></a>Signal input
![](Aspose.Words.fb1d137f-ec18-4dcb-b31e-9c68839a6377.017.jpeg) 아이콘을 탭하여 신호 입력에 대한 입력 설정을 구성합니다. 입력 2에서도 비슷한 구성을 할 수 있습니다.

## <a name="_toc_250009"></a>Scan configurations

![](Aspose.Words.fb1d137f-ec18-4dcb-b31e-9c68839a6377.019.jpeg)아이콘을 탭하여 스캔 신호에 대한 설정을 구성합니다.

## <a name="_toc_250008"></a>Modulation configuration

![](Aspose.Words.fb1d137f-ec18-4dcb-b31e-9c68839a6377.021.jpeg)아이콘을 탭하여 변조 신호에 대한 설정을 구성합니다.



![](Aspose.Words.fb1d137f-ec18-4dcb-b31e-9c68839a6377.022.png)

## <a name="_toc_250007"></a>Digital filter configuration
Immediately after the demodulator function, there is a digital filter designed to remove unwanted signal components. This is highly configurable; just tap the lowpass filter icon.

![](Aspose.Words.fb1d137f-ec18-4dcb-b31e-9c68839a6377.023.png)



|ID|Description|ID|Description|
|:---|:---|:---|:---|
|1|	Configure lowpass filter corner frequency:tap to enter frequency or touch and drag	|5|	Tap to select filter type|
|2|	Toggle between magnitude or phase plots	|6|	Tap to select filter order|
|3|	Tap to select filter shape	|7|	Toggle view of poles/zeroes of filter|
|4|	Fixed sample rate of 78.125 MHz	|8|	Tap to enter corner frequency|

Filter shapes

The shape of the filter can be selected by tapping the filter icon. There are two pre-defined filter shapes and a fully customizable filter option.

![](Aspose.Words.fb1d137f-ec18-4dcb-b31e-9c68839a6377.025.png)

## <a name="_toc_250006"></a>PID controllers
The Moku:Pro Laser Lock Box implements two cascaded PID controllers: a fast controller and a slow controller. The input of the slow PID controller is the output of the fast PID controller.

Both the fast and slow PID controllers can be configured graphically by dragging interactively on the magnitude chart or by tapping on cross-over tabs and entering frequency or gain on the soft keypad.

![](Aspose.Words.fb1d137f-ec18-4dcb-b31e-9c68839a6377.026.png)The PID controller provides full control over proportional, integral, and derivative gain profiles with saturation levels available for the integral and derivative components. The PID’s transfer function is updated in real time.
















ID	Description	ID Description

![ref1]

1. Drag or tap to enter integrator crossover frequency
1. ![ref2]Drag or tap to enter differentiator crossover frequency
6. Close the PID controller interface

6. Proportional, integrator, differentiator, double integrator (only on the fast controller), integrator saturation, and differentiator saturation settings


![ref2]

1. ![ref2]Toggle between magnitude or phase plots	8	Drag or tap to enter proportional gain
1. Drag or tap to enter integrator saturation	9	Swipe to adjust selected PID parameter

![ref2]

1. ![ref3]Tap to set differentiator saturation

## <a name="_toc_250005"></a>Local oscillator
The demodulation signal source can be configured in the settings dialog.

![](Aspose.Words.fb1d137f-ec18-4dcb-b31e-9c68839a6377.027.jpeg)


## <a name="_toc_250004"></a>Demodulation
The demodulation mode determines which reference oscillator is used to demodulate the input signal.

Modulation

The input signal can be demodulated with the modulation signal, which is user-configured here. This local oscillator is locked to the modulation signal with a frequency range from 1 mHz to 300 MHz.

Internal

The input signal can be demodulated with an internally generated reference signal. This local oscillator is derived from the Moku:Pro internal clock and thus shares the same timebase. The frequency range of the internal reference is 1 mHz to 600 MHz.

External

The input signal can be demodulated by a direct external reference, permitting the use of non- sinusoidal demodulation using the input signal applied on input 2.

External (PLL)

External (PLL) mode enables the Laser Lock Box to lock to an externally sourced demodulation reference applied to input 2. This mode uses a digitally implemented phase-locked loop (PLL) to track the phase of the external reference with a user configurable bandwidth. To configure the bandwidth of the PLL, tap the PLL icon to select the bandwidth between 1 Hz to 1 MHz. The PLL will automatically lock to the strongest harmonic of the external reference in the range of

10 Hz to 600 MHz with a manually configurable local phase shift. The PLL can be manually set as low at 10 Hz. The PLL can be frequency multiplied up to 250x or divided down to 1/8x with the Multiplier for use as local oscillator, minimum Multiplier step size is 1/8th. The reacquire button can be used to relock to the external reference.

None

The demodulation step can be bypassed by selecting “None.” This enables modulation-free locking techniques such as DC locking, fringe-side locking, and tilt locking.

# <a name="_toc_250003"></a>Lower User Interface
Use the lower user interface to either configure the locking stages or display the half screen Oscilloscope or Data Logger.
## <a name="_toc_250002"></a>Locking stages
![](Aspose.Words.fb1d137f-ec18-4dcb-b31e-9c68839a6377.028.png)


|ID|Description|ID|Description|
| :- | :- | :-: | :- |
|1|Lock stage 1 of (up to) 3|7|Disengage the actions defined in the locking stage|
|2|Remove a certain action in the locking stage|8|Tap to connect the slow PID to Output 1 to enable the slow feedback|
|3|Add a new locking stage (allows up to 3 stages at maximum)|9|Tap to connect the fast PID to Output 2 to enable the fast feedback|
|4|Remove a certain locking stage|10|Tap to enable/disable the scan signal|
|5|Engage the actions defined in the locking stage|11|Tap to switch to the Oscilloscope to view the error signal, where the user can select the locking point|
|6|Add a new action in the locking stage|||
![ref3]

Add action

Choose any of the available actions to add to each locking stage. When engaged, all of the actions associated with that stage will be enabled simultaneously.

## <a name="_toc_250001"></a>Oscilloscope
The Moku:Pro Laser Lock Box includes a built-in Oscilloscope, enabling you to observe and record data of up to four signals at a time in the Laser Lock Box’s processing chain.


![](Aspose.Words.fb1d137f-ec18-4dcb-b31e-9c68839a6377.029.jpeg)

|ID|Description|ID|Description|
| :- | :- | -: | :- |
|1|Close Oscilloscope panel|7|Tap to select trigger tab|
|2|Select Lock Assist|8|Tap to select measurements tab|
|3|Share Oscilloscope data|9|Tap to set Oscilloscope to full screen|
|4|Reveal/hide settings sidebar|10|Pause/run Oscilloscope|
|5|Tap to select channel tab|11|Tap to add time/voltage cursors, or drag right or drag up to create a cursor|
|6|Tap to select timebase tab|||


The Oscilloscope will appear automatically when a probe point ![](Aspose.Words.fb1d137f-ec18-4dcb-b31e-9c68839a6377.030.png) is activated.

You can hide the Oscilloscope by pressing the ![](Aspose.Words.fb1d137f-ec18-4dcb-b31e-9c68839a6377.031.jpeg) icon and reveal it by pressing the ![](Aspose.Words.fb1d137f-ec18-4dcb-b31e-9c68839a6377.032.jpeg) icon.

Lock Assist feature

The Lock Assist can only be enabled after the locking stage is configured. When the Lock Assist is enabled, the trigger settings will be configured to synchronize the oscilloscope traces with the scan waveform. Selecting one of the error signal’s zero crossings will then adjust the output offset to the corresponding voltage and engage the first locking stage which is not already fully engaged.


Additional details about the Oscilloscope can be found in the Moku:Pro Oscilloscope manual.

## <a name="_toc_250000"></a>Data Logger
The built-in Data Logger allows you to acquire data from up to four probe points at a time at a maximum sampling rate of 2.5 MSa/s with three or four channels, 5 MSa/s with two channels and 10

MSa/s with one channel. To access the data acquisition menu, press the ![](Aspose.Words.fb1d137f-ec18-4dcb-b31e-9c68839a6377.033.png)icon. More details

about Data Logger are available in the Moku:Go Data Logger manual.

![](Aspose.Words.fb1d137f-ec18-4dcb-b31e-9c68839a6377.034.png)

ID	Description

![ref1]

1. ![ref2]Select the sampling rate at which your measurement is recorded
1. Upload saved data

![ref2]

1. ![ref2]Select between Normal, Precision, or Peak Detection acquisition modes
1. Change filename and comments for the logged file

![ref2]

1. ![ref2]Record a new measurement
1. Configure measurement duration

![ref2]

1. ![ref3]Configure when to begin recording data


The embedded Data Logger can stream over a network or save data on Moku:Pro. For details, refer to the Data Logger user manual. More streaming information is in our API documents at apis.liquidinstruments.com.
