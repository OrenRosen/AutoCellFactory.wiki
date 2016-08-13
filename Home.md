The **`AWCellFactory`** is base on the **`Model-View-ViewModel (MVVM)`** architacture, which basically means that the cell owns a `ViewModel` (called a `presenter`), which holds the model, and when the `AWCellFactory` sets the model, the presenter automatically calls `reloadView` and triggers the `configureView` at the Cell. A flappy diagram will look like this:

 ![](https://cloud.githubusercontent.com/assets/5252381/17618351/e7bec226-6087-11e6-9865-3229451c2867.png)

In the `configureView`, the cell configures itself by asking the presenter the fields it needs.

## How To Use

### Presenting a model in `UITableViewCell`

Let's say the model is a simple class/ struct -
```swift
struct SomeCellModel { 
    var name: String = ""
}
```

You will need to go over the next simple steps to make it work:

**The Presenter:**

Create a presenter for the cell, subclass of `AWBasePresenter`, with a generic type as your model. In this case - `SomeModel`.

The presenter is the only one that will know about the model, and will give the cell the configuration based on this model. Its superclass will take care for automatic reloading the view when the model is set

It must include `required init()`, so `AWBasicCell`, which owns the presenter, could automatically initial it, without involving the subclass
```swift
class SomeCellPresenter: AWBasePresenter<SomeCellModel> {
    required init() {}
}
```

**The cell**

Create a subclass of `AWBasicCell`, with a generic type as your presenter. In this case - `SomeCellPresenter`.

```swift
class SomeCell: AWBasicCell<SomeCellPresenter> {
    func configureCell() {
        // Do some configuration for your cell
    }
}
```
The generic type will promise that the superclass will init the presenter with this type, and will trigger `configureCell` automatically when the model is set

Be sure you create a nib file for that cell, named exactly like the cell, and set the reuse identifier in the same name

![](https://cloud.githubusercontent.com/assets/5252381/17617553/75fc819a-6083-11e6-9eba-6039f806337c.png)

