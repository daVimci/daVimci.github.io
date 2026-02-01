---
title: " Introduction of the Ebers-Moll model of BJT"
date: 2026-02-01
# star: false
draft: true
categories:
  - Semiconductor Physics
tags:
  - BSIM model
description: Derive the Ebers-Moll equation for BJT
---

{{< katex >}}

## Fundamentals of BJT Operation

Before we discuss the current operation of BJT, we can consider the p-n junction with reverse bias which is depicted in (A) of Fig.1. As we know the strength of the reversed current of the diode only depends on the length of diffusion of depletion region and the density of the minority carriers(\\(\-I_0 \propto \frac{D_p}{Lp}P_n +\frac{D_n}{L_n}n_p \\)), rather the size of the in built-in electric field and and reversed bias. As a result, it's possible to increase the reverse current by increasing the rate of generation of the minority carrier in the depletion region. One common method is optical excitation of the EHPs(electron-hole pairs) with light which is inspired from Einstein's photoelectric effect(It's shown in (A) of Fig. 1 and in Fig. 2).

Hence, there raises an interesting question: Is it possible to inject the minority carriers by *electrically* instead of optically? If so, we can only just adjust the rate of the minority carriers which is depicted in (B) of Fig. 1. The answer is: Yes, and the convention way is using the reversed-bias junction diode attached by the heavy doped junction diode the forward-bias. With this setup, the injection of the heavy doped holes(\\(p^+\\)) can participate into the reversed-bias junction by diffused into depletion region with enough diffusion length, which is depicted in Fig. 3. Hence, The forward-bias junction can be regarded as the carriers injection, by tuning the strength of the forward current to vary the rate of the minority carriers in the reversed-bias junction.

![](./optical_gen.png "Fig. 1 (A)Optical generation; (B)Minority carrier injection by a hypothetical device.[1]")

![](./IV_gen.png "Fig. 2 Junction I-V characteristics as a function of EHP generation.[1]")



## Reference

[1] B. G. Streetman and S. K. Banerjee, *Solid State Electronic Devices*, 7th ed. Upper Saddle River, NJ: Pearson, 2016.
