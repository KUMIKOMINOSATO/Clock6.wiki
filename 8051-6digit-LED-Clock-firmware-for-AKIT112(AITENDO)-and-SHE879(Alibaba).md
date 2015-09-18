# Welcome to the Clock6 wiki!
This project has been started for achieve compatible firmware on AKIT112/SHE879 which does not provide source code.<BR>
Reason of this project was caused as some of MCU was not written with right image on it.

# Hardware Spec (Common)
CPU: AT89C2051 (2KB Flash)<BR>
Clock: 12MHz (XTAL)

# Hardware Spec (DELTA)
[LED Pin Assignment](https://ja.wikipedia.org/wiki/7%E3%82%BB%E3%82%B0%E3%83%A1%E3%83%B3%E3%83%88%E3%83%87%E3%82%A3%E3%82%B9%E3%83%97%E3%83%AC%E3%82%A4#/media/File:7_segment_display_labeled.svg)<BR>
AKIT112<BR>
 LED selector       Port3. B5 B4:B3 B2:B1 B0<BR>
 Segment assignment Port1 B6(G),B5(F),B4(E),B3(D),B2(C),B1(B),B0(A)<BR>
SHE879<BR>
 LED selector Port3. B0 B1:B2 B3:B4 B5<BR>
 Segment assignment Port1 B6(C),B5(E),B4(D),B3(G),B2(F),B1(B),B0(A)<BR>

# Reference
[AITENDO AKIT-112](http://www.aitendo.com/product/4075)<BR>
[AKIT-112 SCHEMATIC](http://aitendo3.sakura.ne.jp/aitendo_data/product_img/aitendo-kit/AKIT/112/AKIT-112_sch.pdf)<BR>
[Alibaba SHE-879](http://www.aliexpress.com/item//2055302133.html?aff_platform=aaf&sk=RN7QNnUzb%3A&cpt=1442481021471&aff_trace_key=4b30586cfb97446b935911f6eade614b-1442481021471-02555-RN7QNnUzb)

# Software Branch
## main
* Timer0 250us(8bit)<BR>
Timer0 process is accurate with hardware base and just counting right timer logic only<BR>
* Timer1 2.5ms(16bit) High Priority<BR>
Timer1 process is not accurate but pickup accurate timer counter by Timer0 for counting accurate accumulative timer.<BR>
* Main logic has been performed as running due to short interval interrupt.

## optimize
* Timer1 2.5ms(16bit) LED_SCAN (dynamic illuminate)<BR>
Timer1 process is handling 6LED segment data output with sequentially.<BR>
* Timer0 25ms(16bit) Tick base for clock logic High Priority<BR>
Timer0 process is handling accurate timing for clock logic with peek Timer0 value as passing time for compensate next timing.<BR>
* Main logic has been performed idle and wake up with Timer0 for clock logic start

