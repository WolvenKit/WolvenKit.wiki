# How to add a dialogue

⚠️ If you just want want to use a simple dialogue, check [Interactions.cs](https://github.com/WolvenKit/WolvenKit/blob/main/WolvenKit.App/Interaction/Interactions.cs). No need to reimplement the wheel!

## Model
1. Create a dialogue model (YourDialogueAppViewModel) under `WolvenKit.App/ViewModels/Dialogs`. This class will hold the **logic** for your dialogue, as well as the **values** that you want to have available after the dialogue closed.

## View

1. Create a .xaml file for your dialogue under `WolvenKit/Views/Dialogs`. This class will hold the UI (`.xaml`) and the UI specific logic (`.xaml.cs`)
2. In the .xaml.cs, hook up the model:
```cs
public partial class YourNewDialogView : IViewFor<YourDialogueAppViewModel>
```
3. In the .xaml, hook up the model:
```xaml
<Window
    x:Class="WolvenKit.Views.Dialogs.YourNewDialogView"
    <!-- here's more xaml -->
>
```

## .xaml: more optional properties
You can add more stuff in the `Window` definition for convenience/functionality. Here are a few examples: 

### Data context
This will give you auto completion and type checks for `WolvenKit.Views.Dialogs.YourNewDialog`
```xaml
    DataContext="{Binding RelativeSource={RelativeSource Self}, Path=ViewModel}"
```

### Auto-focus a field
This will set keyboard focus to the textbox specified in the `ElementName`
```xaml
    FocusManager.FocusedElement="{Binding ElementName=MyCoolNewTextbox}"
```

### Always on top
This will make sure that the dialogue is always on top, even if you tab out of WKit
```xaml
    Topmost="True"
```

### Position: center of screen
```xaml
    WindowStartupLocation="CenterScreen"
```

### Size: fit content
```xaml
    SizeToContent="WidthAndHeight"
```

You should provide a minimum width and height using:
```xaml
   MinWidth="640"
   MinHeight="480"
```
Change values based on the requirements of your view. You should use responsive values to
scale the dialog based on user's screen resolution (option Scale UI in Settings). It can be
done using known values from [App.Sizes.xaml](https://github.com/WolvenKit/WolvenKit/blob/main/WolvenKit/Themes/App.Sizes.xaml#L182).
You can either use them, or if needed, add new ones for your specific dialog, see [these guidelines](https://github.com/WolvenKit/WolvenKit/blob/main/docs/CONTRIBUTING.md#xaml).

# Register the view (optional)
If you want your dialogue view to be available in the main menu, you need to make it available via [Interactions.cs](https://github.com/WolvenKit/WolvenKit/blob/main/WolvenKit.App/Interaction/Interactions.cs) -> [MainView.xaml.cs.cs](https://github.com/WolvenKit/WolvenKit/blob/main/WolvenKit/Views/Shell/MainView.xaml.cs).

## Set up the hook
In [Interactions.cs](https://github.com/WolvenKit/WolvenKit/blob/main/WolvenKit.App/Interaction/Interactions.cs), add a new method with a tuple for your arguments:
```cs
    public static Func<(string, string), YourDialogueAppViewModel?> ShowMyNewDialogue { get; set; } = _ => throw new NotImplementedException();
```

## Register the dialogue
In [MainView.xaml.cs](https://github.com/WolvenKit/WolvenKit/blob/main/WolvenKit/Views/Shell/MainView.xaml.cs), implement the actual dialogue logic: 
```cs
  Interactions.ShowMyNewDialogue = (string arg1, string arg2) =>
    {
      var dialog = new CreatePhotoModeAppDialog(param.activeProject, param.settingsManager);
      if (dialog.ShowDialog() != true)
      {
        return null;
      }
      return dialog.ViewModel;
    };
```

That's it, time to implement the logic.