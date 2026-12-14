---
title: Exploring gesture recognisers in .NET MAUI
tag:
    - dotnet maui
    - programming
omit: true
---

Gestures are easier to understand when you can feel them. So I built a small [MAUI Gestures Demo](https://github.com/tonyedwardspz/maui-gestures-demo) that lets you try each gesture recogniser and watch what happens as you interact with it.

The app is built with .NET MAUI 11 and currently targets Android. Each gesture gets its own page. You'll find an interactive example, live event feedback and a code sample you can copy straight into your own project.

Here's what it covers. Each link goes to the relevant Microsoft documentation.

| Gesture | What you can try in the demo |
|---|---|
| [Long press](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/gestures/long-press) | Compare Android’s system timeout with a custom hold duration. |
| [Tap](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/gestures/tap) | Try single and double taps, with counters and touch positions. |
| [Swipe](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/gestures/swipe) | Swipe in four directions and adjust the minimum distance. |
| [Pan](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/gestures/pan) | Move a card within a bounded area and watch its position and gesture state. |
| [Pinch](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/gestures/pinch) | Zoom an image with two fingers, view the scale and reset it. |
| [Drag and drop](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/gestures/drag-and-drop) | Transfer text from a source card to a target and inspect the events. |

## How recognisers fit together

The pattern is simple. Attach a recogniser to a view, configure it, then handle its events.

Every `View` has a `GestureRecognizers` collection, so you're not limited to buttons and other controls that already respond to input. A `Label`, an `Image`, a `Border` or even a whole layout can respond to touch. You can attach several recognisers to the same view. And you can add them in XAML or in C#, whichever suits the code you're writing.

## Tap

Let's start with the most common one. This XAML adds double-tap recognition to a `ContentView`:

```xml
<ContentView x:Name="TapPad"
             BackgroundColor="Purple"
             HeightRequest="120">
    <ContentView.GestureRecognizers>
        <TapGestureRecognizer NumberOfTapsRequired="2"
                              Tapped="OnTapped" />
    </ContentView.GestureRecognizers>
</ContentView>
```

The handler can also tell you where the tap happened:

```csharp
void OnTapped(object? sender, TappedEventArgs e)
{
    Point? position = e.GetPosition(TapPad);
    System.Diagnostics.Debug.WriteLine($"Tapped at {position}");
}
```

`GetPosition` takes the element you want the coordinates to be relative to. Pass `null` to get them relative to the window. The return type is a nullable `Point`, so check for `null` before you use it.

Set `NumberOfTapsRequired` to `1` and you've got single-tap recognition. In the demo, single and double taps live on separate pads, and that's deliberate. If you put both recognisers on one view, a double tap raises the single-tap event first and then the double-tap event. Older versions behaved differently on Windows and Android. A [fix in dotnet/maui#16235](https://github.com/dotnet/maui/issues/16235) made both platforms work this way. If a single tap does something you can't undo, put the two gestures on separate elements.

The demo uses event handlers, but you don't have to. Using MVVM? You can bind to a command instead:

```xml
<TapGestureRecognizer Command="{Binding SelectItemCommand}"
                      CommandParameter="{Binding .}" />
```

You can also create the same recogniser in code. That's handy when you build views at runtime:

```csharp
var tap = new TapGestureRecognizer { NumberOfTapsRequired = 2 };
tap.Tapped += OnTapped;
TapPad.GestureRecognizers.Add(tap);
```

## Swipe

Swipe works the same way. You set a direction and a minimum distance on the recogniser:

```xml
<SwipeGestureRecognizer Direction="Left"
                        Threshold="100"
                        Swiped="OnSwiped" />
```

`Threshold` is measured in device-independent units, and it defaults to 100. Try changing it in the demo. You'll quickly feel the difference between a short flick and a deliberate swipe.

The demo page uses four recognisers, one for each direction. They can all share a single handler, because `SwipedEventArgs` tells you which direction was recognised:

```csharp
void OnSwiped(object? sender, SwipedEventArgs e)
{
    System.Diagnostics.Debug.WriteLine($"Swiped {e.Direction}");
}
```

Keep in mind that swipe fires once. You get a single event after the movement passes the threshold, with no updates along the way. If you want to follow the user's finger, use pan instead.

## Long press

Long press is where this app started. .NET MAUI 11 includes a built-in `LongPressGestureRecognizer` with a duration setting:

```xml
<LongPressGestureRecognizer MinimumPressDuration="3000"
                            LongPressed="OnLongPressed" />
```

There's a platform detail to watch for here. **Android ignores `MinimumPressDuration` and uses its own system long-press timeout.** Set the property to three seconds and, on Android, you still won't get a three-second hold. It's documented in the [property’s platform notes](https://learn.microsoft.com/en-us/dotnet/api/microsoft.maui.controls.longpressgesturerecognizer.minimumpressduration?view=net-maui-11.0), but it's easy to miss.

The long-press page shows that behaviour next to a custom hold timer. The custom version starts counting when the user touches down. It cancels if they let go early, move too far or leave the page.

## Pan

Pan and pinch are different. They don't raise a single event. They raise a stream of updates for as long as the gesture lasts, and each update has a `GestureStatus`: `Started`, `Running`, `Completed` or `Canceled`.

On the pan page, you drag a card around and the app keeps it inside the available space. There's one detail that trips people up. `TotalX` and `TotalY` are measured from where the *current* gesture started, not from the card's original position. So save the card's position when each pan starts, then add the movement to it:

```csharp
double startX, startY;

void OnPanUpdated(object? sender, PanUpdatedEventArgs e)
{
    switch (e.StatusType)
    {
        case GestureStatus.Started:
            startX = Card.TranslationX;
            startY = Card.TranslationY;
            break;

        case GestureStatus.Running:
            double maxX = Math.Max(0, (PanArea.Width - Card.Width) / 2);
            double maxY = Math.Max(0, (PanArea.Height - Card.Height) / 2);
            Card.TranslationX = Math.Clamp(startX + e.TotalX, -maxX, maxX);
            Card.TranslationY = Math.Clamp(startY + e.TotalY, -maxY, maxY);
            break;

        case GestureStatus.Canceled:
            Card.TranslationX = startX;
            Card.TranslationY = startY;
            break;
    }
}
```

The card starts in the centre of `PanArea`, so the limits work in both directions from there. If the gesture is cancelled, the card goes back to where it started.

Notice where the recogniser lives. It's attached to the stationary `PanArea`, not the card, and the card has `InputTransparent="True"`. If the recogniser sat on the card, the view you're measuring against would move underneath the finger. Attaching it to the area that stays put keeps the coordinates steady.

Why `TranslationX` and `TranslationY`? They move the view without triggering a layout pass. The card is drawn in a new place, and the surrounding layout stays as it is. With updates arriving many times a second, that makes a difference.

## Pinch

The pinch page lets you scale an image between 0.5× and 3×. It has a catch similar to pan's. `e.Scale` is the change since the *previous* update, not the total scale. A value of `1.02` means "2% bigger than a moment ago". So you multiply it into the current scale rather than assigning it:

```csharp
void OnPinchUpdated(object? sender, PinchGestureUpdatedEventArgs e)
{
    if (e.Status == GestureStatus.Running)
        ZoomImage.Scale = Math.Clamp(ZoomImage.Scale * e.Scale, 0.5, 3);
}
```

Like pan, the recogniser sits on a stationary viewport that clips the image as it grows. The demo also puts the starting scale back if the gesture is cancelled.

The demo keeps things simple and zooms around the centre of the image. If you'd rather zoom towards the user's fingers, `e.ScaleOrigin` gives you the point between them, relative to the view. The [pinch documentation](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/gestures/pinch) has a full example. One Android quirk: the fingers need to start a reasonable distance apart. Put them too close together and scaling won't start.

Both pages show the current gesture state, so you can see exactly when an interaction starts, runs and completes. Handle `Canceled` as well as `Completed`. Otherwise an interrupted gesture can leave your view somewhere the user never meant to put it.

## Drag and drop

Drag and drop needs two recognisers: a `DragGestureRecognizer` on the source and a `DropGestureRecognizer` on the target. Data moves between them in a data package.

```xml
<ContentView>
    <ContentView.GestureRecognizers>
        <DragGestureRecognizer CanDrag="True"
                               DragStarting="OnDragStarting"
                               DropCompleted="OnDropCompleted" />
    </ContentView.GestureRecognizers>
</ContentView>

<ContentView x:Name="DropTarget">
    <ContentView.GestureRecognizers>
        <DropGestureRecognizer AllowDrop="True"
                               DragOver="OnDragOver"
                               DragLeave="OnDragLeave"
                               Drop="OnDrop" />
    </ContentView.GestureRecognizers>
</ContentView>
```

The source puts text into the package. The target reads it back out:

```csharp
void OnDragStarting(object? sender, DragStartingEventArgs e)
{
    e.Data.Text = "Hello from MAUI";
}

void OnDragOver(object? sender, DragEventArgs e)
{
    e.AcceptedOperation = DataPackageOperation.Copy;
}

async void OnDrop(object? sender, DropEventArgs e)
{
    e.Handled = true;
    var text = await e.Data.GetTextAsync();

    System.Diagnostics.Debug.WriteLine($"Received: {text}");
}
```

`DragOver` is where the target decides whether to accept the drop. `AcceptedOperation` already defaults to `Copy`, so setting it here is really about being explicit. Set it to `DataPackageOperation.None` to turn the drop down, which is useful when a target only accepts certain content. `DragOver` and `DragLeave` are also good places to turn a highlight on and off.

`DropCompleted` fires on the source when the drag finishes, but it doesn't tell you the target got anything. The demo logs both, so you can see the difference. A drag released away from the target still completes, even though nothing was received.

For text and images, use `e.Data.Text` and `e.Data.Image`. For anything else, there's `e.Data.Properties`, a dictionary you can use to pass objects between source and target inside your app.

The demo adds target highlighting, a counter for received drops and a choice of messages to send. Try dragging over the target and moving away before you let go. Then compare the events with a successful drop.

## A few things worth knowing

Building the demo taught me a few things:

- **Gestures and scrolling compete.** Put a pan or swipe recogniser inside a `ScrollView` or `CollectionView` and both want the same touches. That's why only the event log scrolls in the demo. The touch areas sit outside any scrolling parent. If your layout needs both, test the combination early.
- **Something has to be hit.** If a recogniser never fires, check that the view has a size and nothing is sitting on top of it. Every pad in the demo puts its labels in a layout with `InputTransparent="True"`, so touches pass through to the pad that owns the recogniser.
- **Gestures are hard to discover.** Nothing on screen tells someone that a card can be swiped or long-pressed. Some gestures are also hard to perform with assistive technology. For anything important, offer a visible alternative, such as a button or a menu item.

## Try it yourself

Every page has an event log. You can copy it along with device and framework details, clear it between attempts or jump to that page's code example.

You'll find the [source and build instructions on GitHub](https://github.com/tonyedwardspz/maui-gestures-demo). Start with the long-press comparison. Change the duration and watch the timestamps. It's a good reminder that the platform notes matter just as much as the API itself.
