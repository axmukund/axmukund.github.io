---
layout: layouts/base.njk
tags:
  - posts
title: Calculating the expiratory time constant for fun and profit
description:
date: 2026-12-14
---
# Calculating the expiratory time constant for fun and profit

Occasionally one needs to mechanically ventilate patients at relatively fast respiratory rates. This might be for ARDS-style lung protective ventilation, or (for example) in relatively healthy patients in the OR who've been insufflated for a laparoscopic procedure, where peak pressures are increased due to insufflation and you have a bunch more CO$_\mathsf{2}$ all of a sudden that you need to blow off. 

In pretty much every mode of mechanical ventilation that is non-spontaneous, inhalation is active (i.e. the ventilator pushes pressurized air/oxygen into the lung) while exhalation is passive (the ventilator stops pushing and lets the lungs just kind of squeeze the gas out). So while you can repeatedly push gas _in_ quickly, the gas coming out comes out at its own pace. If you drive the respiratory rate up too quickly, the exhalation time becomes too short for enough air to leave, and you get _air trapping_. 

So: can we make figure out exactly how long someone's lungs need to exhale without just cranking the respiratory rate and seeing where they begin air trapping? Yes, yes we can. 

## The lung compliance curve 

The pressure-volume relationship in the (non-fully-deflated) lung follows a sigmoidal shape^{This shape during dynamic breathing is actually slightly different during inspiration and expiration, but we will calmly ignore this and pretend like everything is fine. In practice, this works out well enough.}. Behold, a curve from [The Bible](https://derangedphysiology.com/main/cicm-primary-exam/respiratory-system/Chapter-031/static-dynamic-and-specific-compliance):

![Static lung compliance curve](./assets/lung_compliance_static.png)

Let us imagine a typical inspiratory-expiratory back and forth in a mechanically ventilated patient. We will proceed with the standard and relentless notation abuse that characterizes the author's relationship with mathematics writ large. 

We'll assume that from $t=-1$ to $t = 0$ the patient is _inspiring_, and then at $t=0$ to $t=1$ the patient is _expiring_. Further abuse lets us write these times as $t_{-1}, t_0, t_1$. At $t_{-1}$ the patient's total lung volume $V$ is just the expiratory reserve volume, which we will (confusingly enough) denote $V_0$. At $t_0$ then $V = V_F = V_0 + V_T$ where $V_T$ is the tidal volume of the ventilatory breath. Then, at $t_1$ we again have $V = V_0$. At $V_0$ we have an associated pressure $P = P_0$ where $P_0$ is just the set PEEP. At $V_F$ we have another associated pressure $P = P_0 + P_D = P_I$ (which is to say that at full lung volume the pressure is PEEP plus the driving pressure, which is just end-inspiratory pressure). 

At either extreme of volume, compliance ($dV/dP$) is relatively low; in the middle, it is higher. One can treat compliance (especially in a healthy patient in the OR) as static over the entire range of inspiration/expiration; this is tantamount to deciding that one is operating in the middle region of this curve, where it is approximately linear. 

## Expiratory time constants

We will focus on expiration, from $t_0$ to $t_1$. We'll model the lungs here as a balloon with 0 resistance and compliance $C$ (the lung spaces/alveoli), feeding into a tube with 0 compliance and resistance $R$ (the airways). Here's an image of the idea, taken from Google Images with absolutely zero attention paid to the context: 

![](./assets/balloon_straw.png)

We will assume, with the power of magical thinking, that the compliance of this system is static and unchanging throughout inspiration and expiration, and . At the beginning of expiration the lungs are full at volume $V_F$, and so the pressure $P_I$  is just $V_F/C$. 

How quickly, then, does air flow _out_ of the lungs as they passively exhale? Well, airflow $Q$ is the quotient of pressure $P$ with respect to resistance $R$; stated alternately^{All of this is a series of applications of ye olde Ohm's law but ported to other fields. Here we have $V = IR$ but voltage is pressure, current is airflow, and resistance is...resistance. Ah well.}, $Q = P/R$. However, $Q$ is just $-dV/dT$, so now we have (again, notational abuse ensues) $dV/dT = -P/R = -V/RC$. Solving this equation for $V$ gives you $V(t) = V_0 \cdot e^{-\frac{t}{RC}}$. If you squint you'll see this is just an exponential decay formula, with time constant $\tau = RC$ being (in seconds) about how long it takes for the volume to fall to $1/e$ of it's starting value (about 36%). 

## Estimating resistance and compliance

Ok, so how do we estimate resistance and compliance? Well, it's pretty straightforward in a volume control mode. As you may recall, the pressure curve in volume control (assuming you have at least a bit of an inspiratory pause) looks like an initial peak, but then it settles out to a plateau; see yet another image from [God Himself](https://derangedphysiology.com/main/cicm-primary-exam/respiratory-system/Chapter-539/inspiratory-pause-ie-ratio-and-inspiratory-rise-time):

![](./assets/VCAC_curve.png)

The initial rise to peak airway pressures represents the combined forces of airway resistance and alveolar compliance. However, the inspiratory pause zeroes out the contribution of airway resistance (since there's no flow), and the plateau pressure is then a measure of compliance^{Technically, you need a very long inspiratory pause, which often is really difficult to do in the OR, but we will (once again) ignore this minor technicality.}. Resistance $R$ is then $(P_{\mathrm{peak}} - P_{\mathrm{plat}})/Q_i$  and compliance $C$ is $V_T/(P_{\mathrm{plat}} - P_{\mathrm{PEEP}})$, where $Q_i$ is the _inspiratory flow_ and in VC-AC mode can be calculated as $Q_i = V_T/(T_i * r)$ where $V_T$ is the tidal volume, $T_i$ is the ventilator-set duration (in seconds) of inspiration and $r$ is the fraction of that inspiratory time that is spent with active flow, i.e. excluding the inspiratory pause (so for a 10% inspiratory pause, $r = 0.9$). Let's do it altogether, then: 
$$
\begin{align*}
\tau &= RC \\
&= \frac{P_{\mathrm{peak}} - P_{\mathrm{plat}}}{Q_i} \cdot \frac{V_T}{P_\mathrm{plat} - P_\mathrm{PEEP}} \\
&= \frac{P_{\mathrm{peak}} - P_{\mathrm{plat}}}{\frac{V_T}{T_i \cdot r}} \cdot \frac{V_T}{P_\mathrm{plat} - P_\mathrm{PEEP}} \\
&= \frac{P_{\mathrm{peak}} - P_{\mathrm{plat}}}{V_T} \cdot \frac{V_T}{P_\mathrm{plat} - P_\mathrm{PEEP}} \cdot {T_i \cdot r} \\
&=  \frac{P_{\mathrm{peak}} - P_{\mathrm{plat}}}{P_\mathrm{plat} - P_\mathrm{PEEP}} \cdot {T_i \cdot r} 
\end{align*}
$$

The enterprising (read: more intelligent than me) reader may at this point object and point out that this calculation would measure an _inspiratory_ $\tau$, not an _expiratory_ one. This is a) correct, but b) the difference between those two values is often not enough to matter (and, if it is, we ignore it anyways). 

So, how long do the lungs need to finish exhaling? To get 95% of the air out of the lungs (at which point measurement error overtakes everything), you'd want to wait at least a period of $3 \tau$ seconds^{Yes, I know $\tau$ is measured in seconds, but without that buffer the text read $3\tau^3$. Anyways, this is when 95% of the air has left the lungs, at which point the remaining volume is close enough to 0.}. The utility of this is that if you're ever unsure if you're air trapping and you know the resistance and compliance of the lungs, you can estimate $\tau$ and get a sense of how close you are to air trapping city. 
## Some notes on pressure control ventilation

Ok, you might ask, what if you're in a pressure control mode (say, PCV-VG or VC-AF)? Well, you can (in a way) directly estimate $\tau$ by seeing how long it takes for some volume to leave the lungs. Here goes: 

$$
\begin{align*}
V(t) &= V_0 \cdot e^{-\frac{t}{\tau}} \\
V(t)/V_0 &= e^{-\frac{t}{\tau}} \\
\ln{\left(\frac{V(t)}{V_0} \right)} &= -\frac{t}{\tau} \\
\tau &= - \frac{t}{\ln(V(t)/V_0)}
\end{align*}
$$
and, since $\tau = RC$, this gives us a way to estimate $R$:
$$R = -\frac{t}{C \ln(V(t)/V_0)}$$So, it's relatively straightforward: measure your tidal volume, which is $V_0$, then pick a point on the curve at time $t$ after the beginning of expiration, find how much volume is left in the lungs at that point (this is $V(t)$), compute lung compliance as $V_T/(P_I - P_0)$, and it's just plug and chug from there. 

Here's the problem: finding that point is nontrivial. If you simply set V(t) to be 0, you have to then figure out _exactly when_ you finished expiring, and now you're guessing at $t$. So, often, it's easiest to just flip into VC-AC for a hot minute, do your calculations, then go back. 
