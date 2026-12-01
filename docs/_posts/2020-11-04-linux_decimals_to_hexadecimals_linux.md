---
layout: post
title: "Converting Decimals to Hex"
date: 2020-11-04 00:00:00 +0000
categories: linux
---

[Converting Hex to Binary](https://www.binaryhexconverter.com/hex-to-binary-converter) is quite easy.
You just need paper and a pen.
But sometimes you have a sequence of decimal numbers, and you want to calculate their hexadecimal values.
`bc` command is your magic tool.
The `bc` command in Linux is a command-line utility that stands for "basic calculator".
It provides a simple way to perform mathematical calculations within the terminal.
Here's an example of how to use `bc` command for simple mathematical calculation:

{% highlight bash %}
$ echo "2 + 2" | bc
4
{% endhighlight %}

We can use the `bc` command to convert decimal numbers to their hexadecimal equivalent.
`bc` uses two special variables for base conversion:
**`ibase`** (input base) sets the base of the numbers you provide,
and **`obase`** (output base) sets the base of the result.
By default, both are set to 10 (decimal).

For example, we can use `bc` to obtain the hexadecimal values for: `[170 187 204 221 238 255]`:

{% highlight bash %}
$ echo "obase=16; 170;187;204;221;238;255" | bc
AA
BB
CC
DD
EE
FF
{% endhighlight %}

You can play with the `obase` and `ibase` options.
One important note: set `obase` before `ibase`. `bc` reads the `obase` value in the current input base, so after `ibase=16` the value `obase=10` means 16, not 10.
For instance you can convert hexadecimal to decimal like this:
{% highlight bash %}
$ echo "ibase=16; AA;BB;CC;DD;EE;FF" | bc
170
187
204
221
238
255
{% endhighlight %}

If you prefer a browser, this [decimal to hex converter](https://aarrange.com/decimal-to-hex) takes a whole list, one number per line, and shows the steps.

If you want more fun, try this command by yourself:

{% highlight bash %}
$ echo "ibase=10;obase=2; 170;187;204;221;238;255" | bc
{% endhighlight %}
