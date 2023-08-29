# Welcome to Android Pdf Web View

## How to use

```kotlin
val intent = Intent(this, PdfWebViewActivity::class.java)
intent.putExtra(PdfWebViewActivity.EXTRA_STRING_URI, uri.toString())
startActivity(intent)
```

Uri pdf file.