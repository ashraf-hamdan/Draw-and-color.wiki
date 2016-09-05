# Draw-and-color
* IDE     : eclipse
* OS      : android
* min SDK : 14 

# intro 
The purpose of the application is given the power to drawing on the white board or illustration pictures

## Advantages
There is also a range of colors and different sizes to pen and eraser ,
and free Text was added to add any color by hex format.
her method to check color number if correct or not , it return
true if correct number or false it not .

```java
private boolean checkInput(String color) {

		String HEX_PATTERN = "^#([A-Fa-f0-9]{6}|[A-Fa-f0-9]{3})$";

		Pattern pattern = Pattern.compile(HEX_PATTERN);

		Matcher matcher = pattern.matcher(color);

		return matcher.matches();

	}
```

