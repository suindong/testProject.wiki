# iOS 16 LockScreen Widget implementation

From iOS 16, Apple renew the Lock Screen design, now Lock Screen can support widget extension, this article will introduce how to implement an iOS 16 lock screen widget.

<img width="800" alt="Screen Shot 2022-09-26 at 6 16 57" src="https://user-images.githubusercontent.com/12470014/192166037-97e5b35f-f4e3-4a46-88ac-771a7cd805a3.png">



Before iOS 16, there are 3 sizes of widgets (systemSmall, systemMedium, systemLarget), start from iOS 16, there are 3 more widget family which are accessoryInline, accessoryCircular, accessoryRectangular, in this article I will create two Lockscreen Widget which is one stateless Shortcut Widget with accessoryCircular size and another one is a Balance Widget with size accessoryRectangular.

<img width="800" alt="Screen Shot 2022-09-26 at 6 25 44" src="https://user-images.githubusercontent.com/12470014/192166322-f3656b23-8165-467b-bbab-48b771dec1ba.png">


### Requirement

There are some limitation for these new widgets

1. Only support iOS 16 or higher
2. Only support SwiftUI
3. Smaller than systemWidget, so the content need more clear information
4. The color is define by user themselfs, default color is white
5. Circular widget can only display a circular shape

Before we start to implemented, we need Xcode 14 and iOS 16 devices 

### Creat a Widget Extension

1. File -> New -> Target

<img width="600" alt="Screen Shot 2022-09-07 at 15 33 21" src="https://user-images.githubusercontent.com/12470014/192166361-6ca249db-3b4c-462f-8873-ce8454126449.png">

2. Select Widget Extension and Input your target name
<img width="600" alt="Screen Shot 2022-09-07 at 15 33 32" src="https://user-images.githubusercontent.com/12470014/192166367-a977ed58-6b23-4b3e-acb9-b2d97c883e3c.png">

3. Click Activate widget scheme
<img width="600" alt="Screen Shot 2022-09-07 at 15 33 56" src="https://user-images.githubusercontent.com/12470014/192166375-5ea42d3d-2b6a-421f-b84f-c998ca2d9b25.png">

4. Now you can see a preview widget from right column
<img width="600" alt="Screen Shot 2022-09-07 at 15 39 07" src="https://user-images.githubusercontent.com/12470014/192166397-8e955d8f-4533-4735-a61b-8663211308d4.png">


### Shortcut widget
Let's add accessoryCircular to Preview and supported family

```swift
// Preview
struct MyWidget_Previews: PreviewProvider {
    static var previews: some View {
        ShortcutWidgetEntryView(entry: SimpleEntry(date: Date()))
            .previewContext(WidgetPreviewContext(family: .accessoryCircular))
    }
}

// Supported Family
@main
struct ShortcutWidget: Widget {
    let kind: String = "ShortcutWidget"

    var body: some WidgetConfiguration {
        StaticConfiguration(kind: kind, provider: ShortcutWidgetProvider()) { entry in
            ShortcutWidgetEntryView(entry: entry)
        }
        .configurationDisplayName("PayPay widget")
        .description("This is an shortcut widget.")
        .supportedFamilies([.accessoryCircular])
    }
}
```

In the circular widget, we wanna display a PayPay icon with a Pay text

<img width="89" alt="Screen Shot 2022-09-26 at 6 30 43" src="https://user-images.githubusercontent.com/12470014/192166484-a21eadbb-2ff2-4d23-99f5-d3abeff5389f.png">

Let's create a CircluarWidgetView, and put image and text inside 

```swift
struct CircluarWidgetView: View {
    
    var body: some View {
        VStack(spacing: 4) {
            Image("logo_PLogo_White")
                .resizable()
                .frame(width: 24, height: 24)
            Text("Pay")
                .font(.system(size: 10, weight: .semibold))
                .lineLimit(1)
                .minimumScaleFactor(0.1)
        }
    }
}
```

And return CircluarWidgetView for Circular widget family

```swift
struct MyWidgetEntryView : View {
    
    var entry: Provider.Entry

    var body: some View {
        CircluarWidgetView()
    }
}
```
<img width="347" alt="Screen Shot 2022-09-07 at 15 53 37" src="https://user-images.githubusercontent.com/12470014/192166538-4d650ee6-105c-4d5a-9cae-4e9cf9999aea.png">



And we need a transparent white background for this widget, add a ZStack in the top and insert a color background in the first layer

```swift
struct CircluarWidgetView: View {
    
    var body: some View {
        ZStack {
            Color.white.opacity(0.12)
            VStack(spacing: 4) {
                Image("logo_PLogo_White")
                    .resizable()
                    .frame(width: 24, height: 24)
                Text("Pay")
                    .font(.system(size: 10, weight: .semibold))
                    .lineLimit(1)
                    .minimumScaleFactor(0.1)
            }
        }
    }
}
```
<img width="389" alt="Screen Shot 2022-09-07 at 15 54 39" src="https://user-images.githubusercontent.com/12470014/192166551-da0e882d-fa98-4f57-93d8-956c9760efe0.png">


After finished the UI of circular widget, we will implement the behavior of tap, add a Deeplink for this widget click.

```swift
struct CircluarWidgetView: View {
    
    var body: some View {
        ZStack {
            Color.white.opacity(0.12)
            VStack(spacing: 4) {
                Image("logo_PLogo_White")
                    .resizable()
                    .frame(width: 24, height: 24)
                Text("Pay")
                    .font(.system(size: 10, weight: .semibold))
                    .lineLimit(1)
                    .minimumScaleFactor(0.1)
            }
        }.widgetURL(URL(string: "paypay://barcode"))
    }
}
```

#### Shortcut Widget provider

Widget use Provider to support widget update or getting information, but in shortcut widget, we dont' need to provide any state or information, so we can create a simple provider and set the update timeline to .never.

```swift
struct ShortcutWidgetProvider: TimelineProvider {
    func placeholder(in context: Context) -> SimpleEntry {
        SimpleEntry(date: Date())
    }

    func getSnapshot(in context: Context, completion: @escaping (SimpleEntry) -> ()) {
        let entry = SimpleEntry(date: Date())
        completion(entry)
    }

    func getTimeline(in context: Context, completion: @escaping (Timeline<Entry>) -> ()) {
        let timeline = Timeline(entries: [SimpleEntry(date: Date())], policy: .never)
        completion(timeline)
    }
}
```

Now we can see our shortcut widget in Lock Screen!

<img width="400" alt="IMG_0067" src="https://user-images.githubusercontent.com/12470014/192168070-f615fef0-8514-4c58-9bac-c1cc772a0c19.PNG">



## Balance widget

In this section, we are going to create a more complicated widget call Balance Widget, in this Balance widget we will display diffrerent view depend on user's state, and getting information from a remote server, since this widget need more space to display those content, we will use widget family AccessaryRectangular to display it.

<img width="155" alt="Screen Shot 2022-09-26 at 6 34 15" src="https://user-images.githubusercontent.com/12470014/192166601-c5f24bf7-0784-434b-b082-966e879d3fea.png">


Retangular widget has 3 states
1. Unlogin
2. Normal
3. With Balance

<img width="898" alt="Screen Shot 2022-09-26 at 6 37 43" src="https://user-images.githubusercontent.com/12470014/192166716-81bbe2fa-beeb-41dd-a500-2af525c02b77.png">


Create a new widget call BalanceWidget
```swift
struct BalanceWidget: Widget {

    let kind: String = "BalanceWidget"

    var body: some WidgetConfiguration {
        IntentConfiguration(
            kind: kind,
            intent: ConfigurationIntent.self,
            provider: LockScreenBalanceProvider(balanceProvider: MockBalanceProvider())) { entry in
                LockScreenBalanceWidgetEntryView(entry: entry)
            }
            .configurationDisplayName("PayPay Widget")
            .description("Display PayPay Balance")
            .supportedFamilies([.accessoryRectangular])
    }
}
```
Let's create a view call RectangularWidgetView

```swift
struct RectangularWidgetView: View {
    
    var body: some View {
        VStack {}
    }
}
```

Depend on state, the view will have differernt apperance, so let's create a ViewModel to handle this

```swift
struct RectangularWidgetViewModel {
    
    private var entry: BalanceWidgetEntry
    
    var displayDate: String {
        let formatter = DateFormatter()
        formatter.dateFormat = "HH時mm分時点"
        return formatter.string(from: entry.date)
    }
    
    var deeplinkUrl: URL? {
        switch entry.state {
        case .unlogin:
            return URL(string: "paypay://unlogin")
        case .normal:
            return URL(string: "paypay://normal")
        case .balance:
            return URL(string: "paypay://balance")
        }
    }
    
    var balance: Int {
        return entry.balance ?? 0
    }
    
    var showBalance: Bool {
        return entry.showBalance
    }

    init(entry: BalanceWidgetEntry) {
        self.entry = entry
    }
}
```

Return RectangularWidgetView with viewmodel

```swift
struct BalanceWidgetEntryView : View {
    
    var entry: BalanceWidgetProvider.Entry

    var body: some View {
        RectangularWidgetView(viewModel: .init(entry: entry))
    }
}
```

In RectangularWidgetView, we can use ViewModel's state to handle differernt view apperance
First let's start implement Unlogin View

```swift
struct RectangularWidgetView: View {
    
    var viewModel: RectangularWidgetViewModel
    var body: some View {
        VStack {
            Spacer()
            VStack(spacing: 0) {
                HStack {
                    Text("PayPayでお支払い")
                        .font(.system(size: 12, weight: .semibold))
                    Spacer()
                }.padding(EdgeInsets(top: 0, leading: 4, bottom: 0, trailing: 4))
                HStack(spacing: 4) {
                    switch viewModel.state {
                    case .unlogin:
                        VStack {}
                    case .normal:
                        VStack {}
                    case .balance:
                        VStack {}
                    }
                    Spacer()
                }
            }.padding(EdgeInsets(top: 0, leading: 4, bottom: 0, trailing: 4))
            Spacer()
        }
    }
}
```

Implement Unlogin view
```swift
Image("icon_system_userInfo")
    .resizable()
    .frame(width: 36, height: 36)
Text("ログインしてください")
    .font(.system(size: 8, weight: .regular))
    .lineLimit(1)
```

Implement normal view

```swift
Image("icon_system_qrCode_simple_mono")
    .resizable()
    .frame(width: 36, height: 36)
Text("タップして支払う")
    .font(.system(size: 10, weight: .regular))
    .lineLimit(1)
    .minimumScaleFactor(0.1)                        
```

Implement Balance view

```swift                        
Image("icon_system_qrCode_simple_mono")
    .resizable()
    .frame(width: 36, height: 36)
VStack(alignment: .leading, spacing: 2) {
    Text("\(viewModel.balance)円")
        .font(.system(size: 12, weight: .bold))
        .lineLimit(1)
        .minimumScaleFactor(0.1)
    Text(viewModel.displayDate)
        .font(.system(size: 9, weight: .regular))
        .lineLimit(1)
        .minimumScaleFactor(0.1)
}
```

#### Click Behavior

Depend on the state, viewModel will return different deeplink url 

```swift
var deeplinkUrl: URL? {
    switch state {
    case .unlogin:
        return URL(string: "paypay://unlogin")
    case .normal:
        return URL(string: "paypay://normal")
    case .balance:
        return URL(string: "paypay://balance")
    }
}
```

in entryView, add deeplink url
```swift 
.widgetURL(viewModel.deeplinkUrl)
```


#### StaticConfiguration and IntentConfiguration

In Balance Widget provider, we will update widget's information depend on user's login/setting and get user's balance from a backend server, and update accordingly.
In previous shortcut widget we use the default Provider call TimelineProvider, but this time we will use IntentTimelineProvider instead.

Widget provider a way to let user customize their widget by click widget during edit mode, it will show a widget setting page and user can select option that widget provided, user privacy is always the most important thing from the world, so we want let user choose to display Balance in Lockscreen or not, for doing this, we need add a option call showBalance in our widget intent.


<img width="800" alt="Screen Shot 2022-09-26 at 7 24 08" src="https://user-images.githubusercontent.com/12470014/192168257-917fda61-3225-4615-8a74-3d7bb0085d9c.png">

So let's create a Configuration Intent

1. Creat a Widget Configuration Intent
<img width="600" alt="Screen Shot 2022-09-26 at 6 47 12" src="https://user-images.githubusercontent.com/12470014/192167036-d12b3a39-5d1f-470c-91d0-2294509309c9.png">

2. Add a parameter call showBalance, and select type boolean
<img width="600" alt="Screen Shot 2022-09-26 at 6 48 46" src="https://user-images.githubusercontent.com/12470014/192167094-f5f8fe3b-249b-4ec8-85d2-fa76aebd84fa.png">

Instead of TimelineProvider, this time our provider need use `IntentTimelineProvider`
```swift
struct LockScreenBalanceProvider: IntentTimelineProvider {
    
    private let balanceProvider: BalanceProvider
    func placeholder(in context: Context) -> BalanceWidgetEntry {
        BalanceWidgetEntry(
            date: Date(),
            widgetState: .normal,
            balance: nil,
            showBalance: false)
    }
    
    func getSnapshot(for configuration: ConfigurationIntent, in context: Context, completion: @escaping (BalanceWidgetEntry) -> Void) {
        BalanceWidgetEntry(
            date: Date(),
            widgetState: .normal,
            balance: 5000,
            showBalance: configuration.showBalance?.boolValue ?? false)
    }
    
    func getTimeline(for configuration: ConfigurationIntent, in context: Context, completion: @escaping (Timeline<BalanceWidgetEntry>) -> Void) {
        let fiveMinutes = Date().addingTimeInterval(300)
        balanceProvider.getBalance { balance in
            let entry = BalanceWidgetEntry(
                date: Date(),
                widgetState: .normal,
                balance: 5000,
                showBalance: configuration.showBalance?.boolValue ?? false)
            let timeline = Timeline(entries: [entry], policy: .after(fiveMinutes))
            completion(timeline)
        } failure: { error in
            print(error)
            let entry = BalanceWidgetEntry(
                date: Date(),
                widgetState: .unlogin,
                balance: nil,
                showBalance: false)
            let timeline = Timeline(entries: [entry], policy: .after(fiveMinutes))
            completion(timeline)
        }
    }
}
```

Use widget entry to reload widget view
```swift
struct BalanceWidgetEntry: TimelineEntry {
    let date: Date
    let widgetState: State
    let balance: Int?
    let showBalance: Bool
}
```

Variable showBalance will use user's setting configuration's value
``` swift
showBalance: configuration.showBalance?.boolValue ?? false)
```

Call api to get balance

```swift
protocol BalanceProvider {
    func getBalance(success: @escaping (Int) -> Void, failure: @escaping (Error) -> Void)
}
```
<img width="800" alt="Screen Shot 2022-09-26 at 7 15 27" src="https://user-images.githubusercontent.com/12470014/192167967-1df18c6e-0d0d-411c-b31d-d57c35ff4572.png">

Now we have two widgets `ShortcutWidget` and `BalanceWidget`, sometimes we need support also SystemWidgets, so we need use widget bundle to support multiple widgets.

```swift
@main
struct PayPayWidgetBundle: WidgetBundle {

    var body: some Widget {
        // workaround: https://developer.apple.com/forums/thread/711441
        return WidgetBundleBuilder.buildBlock(
            PaypayWidget(),
            OTBWidget(),
            ShortcutWidget(),
            BalanceWidget())
    }
}
```

And since Lock Screen widget can only support iOS 16 below version, we need os condition as well.

```swift
@main
struct PayPayWidgetBundle: WidgetBundle {

    var body: some Widget {
        if #available(iOS 16.0, *) {
            return WidgetBundleBuilder.buildBlock(
                PaypayWidget(),
                OTBWidget(),
                ShortcutWidget(),
                BalanceWidget())
        } else {
            return WidgetBundleBuilder.buildBlock(
                PaypayWidget(),
                OTBWidget())
        }
    }
}
```


Now we finished our two widgets implementation, since iOS 14, apple use widget to provide user a new and convienent way to use our app, and from iOS 16 we can use it even on LockScreen! I think there are many possibility from widget, I hope this article could help you to learn the basic of widget implementation and create more interesting widget.

<img width="800" alt="Screen Shot 2022-09-26 at 7 38 01" src="https://user-images.githubusercontent.com/12470014/192168715-f0cbbf28-537a-4d77-8f39-8e0232504279.png">


In PayPay we always like to try new technologies, so we implemented widgets when iOS14 widgets were just launched. Of course, we will also participate in iOS16 widgets, and we will continue this tradition. We welcome people who like new technologies and ideas to join PayPay.