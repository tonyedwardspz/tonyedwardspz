---
title: A little motion goes a long way in .NET MAUI
tag:
    - dotnet maui
    - programming
---

Small visual details can make an application feel more considered. A button responding to a press, a field clearly showing focus, or an action drawing your attention at the right moment all help explain what’s happening. These details give users feedback as they move through an interface.

That’s what caught my attention with [DotMotion from Horus Studio](https://www.horus.com.uy/dot-motion). Its BorderBeam effect. . . the first release as part of dot motion. . . adds a travelling gradient around an existing control, with optional inner and outer glow. It looks rather nice, but the more interesting question is where that movement can make an application easier to use.

Motion attracts attention, which makes it useful for establishing visual hierarchy. On a page with several cards and actions, a subtle animated border can help a particular element stand out. That might be the next step in a workflow, an available upgrade, or a feature that has just become relevant to the user.

The timing matters as much as the appearance. 

An effect that appears when an action becomes available has a clear relationship to what the user is doing. Keeping that same effect running permanently gives it less meaning, particularly if several other controls are competing for attention.

BorderBeam exposes separate properties for attaching the effect, showing the light and running the animation. Those can be bound to application state, giving you control over when the emphasis appears and how long it lasts. You could, for example, illuminate a card when new content becomes available, then stop the movement after the user interacts with it.

![Dot Motion Controls from Horus Studio](/assets/images/2026/dot-motion-side-by-side.jpg.jpg "Dot motion Controls from Horus Studio"){:loading="lazy"}

There’s also an opportunity to reinforce feedback while work is happening. A moving outline around an action could accompany a “Generating your response” message, keeping the feedback close to the control the user just pressed. The animation communicates activity; the accompanying text explains what that activity means. It doesn’t indicate measurable progress by itself.

Interaction feedback is another useful part of the package. A supported button can brighten while pressed, while a focused text input receives a full, stationary outline. These responses help connect the user’s action with the interface’s reaction and make the current interaction state easier to recognise.

I particularly like that the input’s decorative movement stops during editing. Once someone is typing, a clear focus indicator has a useful job to do. Keeping it stationary gives that indication a more settled appearance while the user concentrates on the field.

There’s a balance to strike, of course. If every card glows and every button pulses, the interface quickly becomes a competition for attention. A restrained palette, a slower animation and selective use will often give the effect more purpose. Important states should remain understandable through labels and other visual cues, and the package’s support for system reduced-motion settings helps accommodate different motion preferences.

From an implementation point of view, DotMotion applies the effect to existing controls through attached properties. The native button remains a button, and the text entry retains its normal editing behaviour. That makes it possible to explore this sort of visual feedback while preserving familiar interactions.

To have a play with those choices, I’ve put together [DotMotion Lab, a small .NET 11 MAUI sample](https://github.com/tonyedwardspz/dot-motion-demo). It lets you compare palettes, movement, beam length and glow settings against a live preview, then try the button and input feedback. There’s also a copyable XAML example once you find a combination you’d like to use.

A big shout-out to **[Horus Studio](https://horus.com.uy/)** for creating and sharing the library. You can explore it on the [DotMotion landing page](https://www.horus.com.uy/dot-motion), or grab the [demo from GitHub](https://github.com/tonyedwardspz/dot-motion-demo) and experiment. 

A little glow, applied with some intent, can give a familiar interface a useful bit of character. 🙌