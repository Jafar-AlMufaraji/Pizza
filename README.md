# Pizza Ordering Program

A Windows Forms app for building a pizza order and seeing the total change with each selection. The order starts at **$30** for a medium pizza with thin crust, no toppings, and dine-in service.

## Download for Windows

**[Download Pizza.exe (v1.0.0)](https://github.com/Jafar-AlMufaraji/Pizza-Ordering-Program/releases/download/v1.0.0/Pizza.exe)** and double-click it to run. Requires Windows with .NET Framework 4.8 or later. No installer or Visual Studio is needed. The executable is unsigned.

![Large takeout pizza with thick crust, mushrooms and olives. The order summary shows a $60 total.](docs/pizza-order.png)

## Try an order

1. Choose a size and crust.
2. Add any combination of extra cheese, onion, mushrooms, olives, tomatoes, and green peppers.
3. Select **Eat In** or **Take Out** and review the summary.
4. Select **Order Pizza**. Cancel to keep editing, or confirm to lock the order. **Reset Form** restores the defaults and unlocks the controls.

Confirmation is local to the app. It does not send an order to a restaurant or process a payment.

## Pricing

| Option | Price |
| --- | ---: |
| Small / Medium / Large | $20 / $30 / $40 |
| Thin / Thick crust | $0 / +$10 |
| Each topping | +$5 |
| Eat in / Take out | No charge |

For example, a large pizza with thick crust, mushrooms, and olives costs **$60** ($40 + $10 + $5 + $5).

## Build from source

Install Visual Studio with the **.NET desktop development** workload and the **.NET Framework 4.8 targeting pack**.

1. Clone this repository or download and extract the ZIP.
2. Open [Pizza.sln](Pizza.sln) in Visual Studio.
3. Press **F5** to run.

To build from a Visual Studio Developer PowerShell in the project directory:

```powershell
msbuild Pizza.sln /p:Configuration=Release
.\bin\Release\Pizza.exe
```

## How it works

- [Form1.Designer.cs](Form1.Designer.cs) defines the WinForms controls, stores prices in their `Tag` properties, and connects the event handlers.
- [Form1.cs](Form1.cs) handles `CheckedChanged` events, updates the summary and total, and manages confirmation and reset.
- [Program.cs](Program.cs) starts the C# application.

## Quick checks

| Action | Expected result |
| --- | --- |
| Start the app | Medium, thin crust, no toppings, eat in, $30 |
| Select small and take out | $20 |
| Select large, thick crust, and all six toppings | $80 |
| Confirm the order | Options and order button become disabled |
| Select Reset Form | Default order returns and controls are enabled |

