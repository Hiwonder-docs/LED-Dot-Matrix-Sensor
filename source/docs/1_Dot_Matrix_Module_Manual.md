# 1. Dot Matrix Module Manual

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image2.png" style="width:300px" />

## 1.1 Dot Matrix Module Description

### 1.1.1 Sensor Introduction

LED dot matrix display module features high brightness, flicker-free display, and easy wiring. It can display numbers, text, and images.

It also includes LEGO-compatible holes for creative DIY designs.

### 1.1.2 Working Principle

The module consists of two red 8x8 LED lamp beads, which can control the dot matrix screen through the driver control chip TM640B.

The working principle of the LED matrix module can be summarized in four aspects:

1)  Luminous characteristics of LED lamp beads: The dot matrix module uses the luminous characteristics of LED lamp beads to control the brightness of LED lamp beads to realize the display of graphics, numbers, letters, etc.

2)  Row-column scanning driving method: The typical driving method of this module is row-column scanning. First, a specific row of LEDs is activated, then the LEDs that need to be lit in that row are controlled, and the process moves to the next row. This method effectively reduces driving complexity and cost, while achieving high refresh rates for smooth display effects.

3)  Serial communication control: The module can also be controlled via serial communication, which requires the corresponding serial module and control program. Serial communication enables more flexible control, allowing the LED matrix module’s display content to be managed via a computer, smartphone, or other devices.

4)  Internal wiring configuration: Matrix modules are classified into two types based on internal wiring: common anode and common cathode. In a common anode module, all the anodes of the LEDs are connected to the row lines; a column input of 1 turns the LED off, while 0 turns it on. In a common cathode module, the configuration is reversed: all the cathodes are connected to the row lines; a column input of 0 turns the LED off, and 1 turns it on.

In summary, the LED matrix module works by combining the four features described above to display and control graphics, numbers, letters, and other characters.

## 1.2 Notice

1.  Do not exceed the rated voltage range during use.

2.  Handle with care during use.

3.  Avoid using the dot matrix module in high temperature or direct sunlight environments.

4.  Avoid dust and moisture, as dust and humidity may affect the display performance of the LED matrix module.

## 1.3 Specifications

For more information of this chip, you may refer to "**[LED dot matrix module schematic](https://drive.google.com/drive/folders/1USmvNhplnaeE574-Y7kb7tMfiN7tfLsR?usp=sharing)**".

### 1.3.1 Pin Instruction

<img class="common_img" src="../_static/media/chapter_1/section_1/media/image2.png" style="width:300px" />

<table class="docutils-nobg" border="1">
<colgroup>
<col style="width: 48%" />
<col style="width: 51%" />
</colgroup>
<tbody>
<tr>
<td style="text-align: left;"><strong>Pin</strong></td>
<td style="text-align: left;"><strong>Instruction</strong></td>
</tr>
<tr>
<td style="text-align: left;">5V</td>
<td style="text-align: left;">5V</td>
</tr>
<tr>
<td style="text-align: left;">GND</td>
<td style="text-align: left;">Ground</td>
</tr>
<tr>
<td style="text-align: left;">DIN</td>
<td style="text-align: left;">Serial data input.
Data changes when CLK is low and is transmitted when CLK is high.</td>
</tr>
<tr>
<td style="text-align: left;">CLK</td>
<td style="text-align: left;">Clock input, input data on the rising edge.</td>
</tr>
</tbody>
</table>

### 1.3.2 Specifications

<table class="docutils-nobg" border="1">
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr>
<td colspan="2" style="text-align: center;">
<strong>Dot Matrix Module</strong>
</td>
</tr>
<tr>
<td style="text-align: center;">
<strong>Parameter</strong>
</td>
<td style="text-align: center;">
<strong>Specification</strong>
</td>
</tr>
<tr>
<td style="text-align: center;">
<strong>Power Supply</strong>
</td>
<td style="text-align: center;">
<strong>DC 5V</strong>
</td>
</tr>
<tr>
<td style="text-align: center;">
<strong>Operating Current</strong>
</td>
<td style="text-align: center;">
<strong>45mA</strong>
</td>
</tr>
<tr>
<td style="text-align: center;">
<strong>Dot Matrix Pixels</strong>
</td>
<td style="text-align: center;">
<strong>8×16</strong>
</td>
</tr>
<tr>
<td style="text-align: center;">
<strong>Dot Matrix Brightness</strong>
</td>
<td style="text-align: center;">
<strong>Adjustable 8 levels of brightness.</strong>
</td>
</tr>
<tr>
<td style="text-align: center;">
<strong>Connector Type</strong>
</td>
<td style="text-align: center;">
<strong>5264-4W</strong>
</td>
</tr>
<tr>
<td style="text-align: center;">
<strong>Number of Pins</strong>
</td>
<td style="text-align: center;">
<strong>4</strong>
</td>
</tr>
<tr>
<td style="text-align: center;">
<strong>Indicator Light (PWR) Description</strong>
</td>
<td style="text-align: center;">
<strong>The PWR LED lights up when powered.</strong>
</td>
</tr>
<tr>
<td style="text-align: center;">
<strong>Product Dimensions</strong>
</td>
<td style="text-align: center;">
<strong>56mmx24mm</strong>
</td>
</tr>
<tr>
<td colspan="2" style="text-align: center;">
<strong>Modular installation, compatible with Lego series.</strong>
</td>
</tr>
</tbody>
</table>

## 1.4 Project Outcome

You can refer to the example tutorials and program demonstrations for each platform in the same directory as this tutorial.