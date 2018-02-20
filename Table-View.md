For now, there is **no** equivalent of the JavaFX [`TableView`]. Most JFoenix Components use internal stylesheets to look the way they do.

Your alternative approaches, for now, include:
* Using a [`JFXTreeTableView`]
* [Using CSS to style a TableView](#using-css-to-style-a-tableview)

### Using CSS to style a [`TableView`]
If you want a [`TableView`] that matches the JFoenix look, adding the following stylesheet to a normal JavaFX [`TableView`] will do the trick.

[jfx-table-view.css](https://github.com/TurekBot/JFXTableView_CSS/blob/master/src/main/resources/tech/ugma/education/jfoenixtableview/jfx-table-view.css)


[`TableView`]: https://docs.oracle.com/javase/8/javafx/api/javafx/scene/control/TableView.html
[`JFXTreeTableView`]: ../blob/master/jfoenix/src/main/java/com/jfoenix/controls/JFXTreeTableView.java