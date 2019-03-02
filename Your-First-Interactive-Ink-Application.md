Your First Interactive Ink Application
======================================

In this pratical, you'll learn how to create and run our first Interactive Ink (abbr. as **IInk** in the following context) application from the [scaffold](https://github.com/jingkecn/myscript-iink-scaffold-android-kotlin):

- How to create an IInk engine.
- How to configure the IInk engine.
- How to initialize and render an IInk view.
- How to interact with an IInk view.

> [!ATTENTION]
>
> In this practical, it is assumed that you have basic fundermentals of Android development (Kotlin).

App Preview
-----------

This simple application displays a page with guidlines, where you can write with your active pen or finger, and get the recognized result showing above your handwriting ink.

Here is what the final app will look like:

![preview](https://github.com/jingkecn/myscript-iink-codelabs-android-kotlin/blob/master/preview/1-hello-iink.gif)

IInk Certificate
----------------

Open the [project](../..) in Android Studio, and run your app on an emulator or on a physical device, you'll see your application crashes and an error showing up in the `logcat` window:

> [!ERROR]
>
> Please replace the content of MyCertificate.java with the certificate you received from the [developer portal](https://developer.myscript.com/getting-started).

![preview-invalid-certificate](https://github.com/jingkecn/myscript-iink-codelabs-android-kotlin/blob/master/preview/1-hello-iink-invalid-certificate.png)

To make it work, you have to go to the [MyScript Developer](https://developer.myscript.com/getting-started) website, select the plarform `Android`, then click `send email` under `Get your certificate` to receive a valid certificate:

![preview-get-certificate](https://github.com/jingkecn/myscript-iink-codelabs-android-kotlin/blob/master/preview/1-hello-iink-get-certificate.png)

Then replace the certificate `MyCertificate.java` by the one you receive from [MyScript Developer](https://developer.myscript.com/getting-started) in the `myscript-certificate` module:

![preview-replace-certificate](https://github.com/jingkecn/myscript-iink-codelabs-android-kotlin/blob/master/preview/1-hello-iink-replace-certificate.png)

Then rebuild and run your app, the error should no longer show up.

IInk Engine
-----------

An IInk application works with an [`Engine`](https://developer.myscript.com/docs/interactive-ink/1.3/android/fundamentals/interactive-ink-runtime/) object, the runtime of MyScript IInk SDK.

> [!ATTENTION]
>
> Please make sure you manage to run your app with a valid certificate. If not, please follow the instructions of [IInk Certificate](#iink-certificate) section.

The scaffold has instantiated an IInk engine for you in [`InteractiveInkApplication`](https://github.com/jingkecn/myscript-iink-codelabs-android-kotlin/blob/master/app/common/src/main/java/com/myscript/iink/app/common/InteractiveInkApplication.kt).

Let the engine create a `ContentPackage`:

```kotlin
/* MainActivity.kt */
private fun init(engine: Engine) = with(engine) {
    // create a package
    val packageFile = File(filesDir, "${hashCode()}.iink")
    try {
      contentPackage = createPackage(packageFile)?.apply {
        createPart("Text Document").let { contentPart = it }
        // TODO: try different parts:
        // - Diagram
        // - Drawing
        // - Math
        // - Text
        // - Text Document
      }
    } catch (e: Exception) {
      Log.e(TAG, "Failed to open package [$packageFile].", e)
    }
    }
}
```

As you can see in code, besides the configurations of `Engine`, a `ContentPackage` and a `ContentPart` are also created. In fact, IInk SDK works with a strutural storage, as stated in the official [docs](https://developer.myscript.com/docs/interactive-ink/1.3/android/fundamentals/storage/):

> `ContentPackage`:
>
> A **package** is a container storing ink and its interpretation as an ordered collection of parts.
> It can be saved as a file on the file system and later reloaded or shared between users.
>
> `ContentPart`:
>
> A **part** corresponds to a standalone content unit that can be processed by iink SDK.

Your First IInk View
--------------------

The user interface (UI) of an IInk application consists of one or multiple [`EditorView`](https://github.com/MyScript/interactive-ink-examples-android/blob/master/UIReferenceImplementation/src/main/java/com/myscript/iink/uireferenceimplementation/EditorView.java)s implemented in `:myscript-iink` module. This is the official implementation of MyScript IInk [samples](https://github.com/MyScript/interactive-ink-examples-android) for Android, and you are [encouraged](https://developer.myscript.com/docs/interactive-ink/1.3/android/fundamentals/rendering/#reference-implementation) by MyScript to use directly the UI implementations of IInk.

Include `editor_view` into the root layout:

```xml
<!-- activity_main.xml -->
<include layout="@layout/editor_view" />
```

Then initialize the `EditorView` in [`MainActivity`](app/1-hello-iink/src/main/java/com/myscript/iink/app/hello/activities/MainActivity.kt):

```kotlin
/* MainActivity.kt */
class MainActivity...{

    private lateinit var editorView: EditorView

    override fun onCreate(savedInstanceState: Bundle?) {
        ...
        // at the end of the lifcycle `onCreate`:
        editorView = findViewById<EditorView>(R.id.editor_view).also { init(it) }
    }

    private fun init(view: EditorView) {
        // TODO: initialize the editor view.
    }
}
```

> [!INFO]
>
> Here we save the `EditorView` instance for later usage.

To initialize the `EditorView`, you'll have to:

1 - plug the `Engine` into the `EditorView`:

```kotlin
/* MainActivity.kt */
engine?.let { editorView.setEngine(it) }
```

2 - Initialize input mode:

```kotlin
/* MainActivity.kt */
editorView.inputMode = InputController.INPUT_MODE_AUTO
```

There are several input modes implemented in [`InputController`](https://github.com/MyScript/interactive-ink-examples-android/blob/master/UIReferenceImplementation/src/main/java/com/myscript/iink/uireferenceimplementation/InputController.java) in the module [`:myscript-iink`](https://github.com/MyScript/interactive-ink-examples-android/tree/master/UIReferenceImplementation):

- [`INPUT_MODE_FORCE_PEN`](https://github.com/MyScript/interactive-ink-examples-android/blob/master/UIReferenceImplementation/src/main/java/com/myscript/iink/uireferenceimplementation/InputController.java#L26): the `InputController` will behave as if all user input were **pen** input.
- [`INPUT_MODE_FORCE_TOUCH`](https://github.com/MyScript/interactive-ink-examples-android/blob/master/UIReferenceImplementation/src/main/java/com/myscript/iink/uireferenceimplementation/InputController.java#L27): the `InputController` will behave as if all user input were **touch** input.
- [`INPUT_MODE_AUTO`](https://github.com/MyScript/interactive-ink-examples-android/blob/master/UIReferenceImplementation/src/main/java/com/myscript/iink/uireferenceimplementation/InputController.java#L28): the `InputController` will automatically behave according to the `pen` or `touch` user pointer input.

> [!WARNING]
>
> [`InputController`](https://github.com/MyScript/interactive-ink-examples-android/blob/master/UIReferenceImplementation/src/main/java/com/myscript/iink/uireferenceimplementation/InputController.java) has also implemented another input mode [`INPUT_MODE_NONE`](https://github.com/MyScript/interactive-ink-examples-android/blob/master/UIReferenceImplementation/src/main/java/com/myscript/iink/uireferenceimplementation/InputController.java#L25), however, it actually results in the same behaviors as [`INPUT_MODE_AUTO`](https://github.com/MyScript/interactive-ink-examples-android/blob/master/UIReferenceImplementation/src/main/java/com/myscript/iink/uireferenceimplementation/InputController.java#L28).
>
> [!INFO]
>
> If you have any further question about it, please go contact the MyScript IInk SDK team or [fire an issue](https://github.com/MyScript/interactive-ink-examples-android/issues/new) under the official repository.
>
> If you have a better idea fixing this, please **fork** [their repository](https://github.com/MyScript/interactive-ink-examples-android) and make a [pull request](https://github.com/MyScript/interactive-ink-examples-android/pulls) to them.

3 - Attach the `ContentPart` to the [`Editor`](https://developer.myscript.com/docs/interactive-ink/1.3/android/fundamentals/editing/#editor-level-configuration) of the `EditorView`:

```kotlin
/* MainActivity.kt */
editorView.editor?.part = contentPart
```

4 - Visualize the `EditorView`:

```kotlin
/* MainActivity.kt */
editorView.visibility = View.VISIBLE
```

> [!INFO]
>
> The `EditorView` is set [invisible](https://github.com/MyScript/interactive-ink-examples-android/blob/master/UIReferenceImplementation/src/main/res/layout/editor_view.xml#L9) by default in the layout `editor_view.xml`.

Now build and run your app, then you'll be able to interact with MyScript IInk, like the [preview](#app-preview) at the beginning of this pratical.

> [!TODO]
>
> Editing: convert, undo, redo, clear...