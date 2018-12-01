# Functions

```new Menu(Title, Subtitle, Offset, spriteLibrary = "commonmenu", spriteName = "interaction_bgd")```

* **Functions**

```AddItem(UIMenuItem)```

```BindMenuToItem(NativeUI, UIMenuItem)```

```ReleaseMenuFromItem(UIMenuItem)```

```Open()```

```Close()```

* **Events**

```IndexChange: (Index)```

```ListChange: (UIMenuListItem, Index)```

```CheckboxChange: (UIMenuCheckboxItem, Checked)```

```ItemSelect: (UIMenuItem, Index)```

```SliderChange: (UIMenuSliderItem, Index, Value)```

```MenuClose: ()```

```MenuChange: (Menu)```

***

```new UIMenuItem(Caption, Description = "")```

* **Functions**

```SetLeftBadge(BadgeStyle)```

```SetRightBadge(BadgeStyle)```

```SetRightLabel(Text)```

* **Variables**

```Text: String```

```Description: String```

```Enabled: Boolean```

```BackColor: Color```

```HighlightedBackColor: Color```

```ForeColor: Color```

```HighlightedForeColor: Color```

***

```new UIMenuListItem(Caption, Description = "", collection = new ItemsCollection([]), startIndex = 0)``` (Extends ```UIMenuItem```)

**Does not support ```SetRightBadge``` and ```SetRightLabel```**

* **Variables**

```Collection: ItemsCollection```

```SelectedItem: string```

```SelectedValue: string```

***

```new UIMenuCheckboxItem(Caption, checked = false, Description = "")``` (Extends ```UIMenuItem```)

**Does not support ```SetRightBadge``` and ```SetRightLabel```**

* **Variables**

```Checked: boolean```

* **Events**

```CheckedChanged: (Checked)```

***

```new UIMenuSliderItem(Caption, Items, Startindex, Description = "", Divider = false)``` (Extends ```UIMenuItem```)

**Does not support ```SetRightBadge``` and ```SetRightLabel```**

* **Variables**

```Index: number```

* **Functions**

<s>```IndexToItem: any```</s>

***

```new Point(X, Y)```

* **Variables**
```X: number```

```Y: number```

***

```new Size(Width, Height)```

* **Variables**

```Width: number```

```Height: number```

***

```new Color(Red, Green, Blue, Alpha = 255)```

* **Variables**

```R: number```

```G: number```

```B: number```

```A: number```

***

```new ItemsCollection(Array)```