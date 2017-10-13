### Writing an `InputStream` into a `File`

```
FileOutputStream fileOutputStream = new FileOutputStream(new File("absolutePath"));
byte[] buffer = new byte[1024];
int length = 0;
while ((length = inputStream.read(buffer)) > 0)
{
	fileOutputStream.write(buffer, 0, length);
}
```