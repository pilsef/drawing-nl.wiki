# Drawing-NL: About

Drawing-NL (DNL) is a framework for Godot allowing users to build static images in a functional / declarative way. 

In DNL, you think in terms of functions that generate Gubers.
A Guber, or Gu for short, is just an element with a size.
It can be an image, a string of text, or a combination thereof.

## Examples

You can create functions that return `Gu`s, and then instance those functions (in terms of naming convention, I've used `Fn` for function definitions and `Rq` for requests, which are bound or partially bound instances of functions).

To change the request that gets executed on launch, open `Boot.gd` and change the exported variable `rq_gu_root` to the desired request.

### Hello World

```
extends FnGu

class_name FnGuHelloWorld

func exec():
	return textd("Hello World").exec()
```

![2024-10-29@18.6.24.png](https://bitbucket.org/repo/67EkMEx/images/2198138813-2024-10-29@18.6.24.png)

Voila, you get a tiny window with only the text "Hello World".

Note: the 'd' in textd is for 'default', corresponding to the default font.




### Improvements

We can scale it up:

```
func exec():
	return scaled(4, textd("Hello World")).exec()
```

![2024-10-29@18.5.5.png](https://bitbucket.org/repo/67EkMEx/images/1195843042-2024-10-29@18.5.5.png)


Embed it in a window of a certain size:

```
func exec():
	return embedded(Color.DIM_GRAY, Vector2(160, 120), textd("Hello World")).exec()
```

![2024-10-29@18.12.9.png](https://bitbucket.org/repo/67EkMEx/images/1295645782-2024-10-29@18.12.9.png)

Or use a combination of functions to decorate our base element, the "Hello World" text.

```
func exec():
	return decorated(
		[
			tinted(Color.BLACK),
			scaled(2),
			padgrounded_a(Color.DARK_RED, 20),
			padgrounded_a(Color.BLACK, 20)
		],
		textd("Hello World")
	).exec()
```

![2024-10-29@18.12.24.png](https://bitbucket.org/repo/67EkMEx/images/2917487642-2024-10-29@18.12.24.png)

Note: "padgrounded" is a combination of `padded` & `backgrounded`.
The `a` is for "all", meaning the image will be padded on all sides (and then have a background applied to it).

### Images

We can also swap our text for an image and easily retain the same decorating behavior:

```
func exec():
	return decorated(
		[
			# tinted(Color.BLACK), # if uncommented, we'd see a black silhouette of the image.
			scaled(2),
			padgrounded_a(Color.DARK_RED, 20),
			padgrounded_a(Color.BLACK, 20)
		],
		img(load("res://tex/owl.png"))
	).exec()
```

![2024-10-29@18.13.4.png](https://bitbucket.org/repo/67EkMEx/images/1727793125-2024-10-29@18.13.4.png)

### Chaining & Storing Requests in Variables

We can chain `Gu`s together. The chain functions take a list of [images, text, or other requests] and a decorating function, which we can store in a variable for readability.

```
func exec():
	var rq_decorate_animal = decorated(
		[
			scaled(2),
			padgrounded_a(Color.DARK_RED, 20),
			padgrounded_a(Color.BLACK, 20)
		]
	)
	
	return chained_img(
		[
			load("res://tex/owl.png"),
			load("res://tex/pelican.png"),
			load("res://tex/pufferfish.png")
		],
		rq_decorate_animal
	).exec()
```

![2024-10-29@18.13.34.png](https://bitbucket.org/repo/67EkMEx/images/2557105898-2024-10-29@18.13.34.png)

### Chaining Behavior

By default, the images will be arranged from left to right. To position them differently, we need to ask ourselves two questions:

• Once I draw an image, at what point (relative to the image) should I draw the next image at?

• Then, relative to this point, in which direction should the image be rendered?

We then pass these two arguments into our chaining function:

```
	return chained_img(
		[
			load("res://tex/owl.png"),
			load("res://tex/pelican.png"),
			load("res://tex/pufferfish.png")
		],
		rq_decorate_animal,
		Pos.BOTTOM_LEFT,
		Dir.DOWN_RIGHT
	).exec()
```

![2024-10-29@18.15.6.png](https://bitbucket.org/repo/67EkMEx/images/3238536316-2024-10-29@18.15.6.png)

We tell DNL that once we draw an image, go to the bottom left corner of that image, and render the next image down & to the right.

Another example, changing `Pos` to `Pos.BOTTOM_RIGHT` :

![2024-10-29@18.15.24.png](https://bitbucket.org/repo/67EkMEx/images/1265681856-2024-10-29@18.15.24.png)

### Putting everything together

For fun, a mockup of Wikipedia's mobile app:

```
extends FnGu

class_name FnGuWikiPage

@export var tex_img = preload("res://tex/pufferfish.png")
@export var str_name = "Pufferfish"
@export var str_classification = "Aquatic creature"
@export var str_desc = "" \
	+ "The pufferfish is a water creature " \
	+ "capable of swimming at high speeds. " \
	+ "Don't approach the pufferfish or " \
	+ "else you will regret it."

func exec():

	var top_block = chained_rq(
		[
			scaled(2.5, textd("Yesterday")),
			space_v(20),
			scaled(1.5, textd("Featured Article")),
			space_v(4),
			scaled(1.5, textd("From English Wikipedia"))
		], Pos.BOTTOM_LEFT, Dir.DOWN_RIGHT
	)
	top_block = tinted(Color.BLACK, top_block)
	
	var rq_photo = decorated(
		[
			scaled(6),
			embedded(Color.SKY_BLUE, Vector2(340, 220)),
			padgrounded_a(Color.BLACK, 10)
		], img(tex_img)
	)
	
	var rq_description = chained_rq(
		[
			scaled(2, textd(str_name)),
			space_v(10),
			textd(str_classification),
			space_v(20),
			textd_multiline(str_desc, 36)
		]
	)
	rq_description = tinted(Color.BLACK, rq_description)
	
	var rq_content = chained_rq(
		[
			top_block,
			space_v(20),
			rq_photo, 
			space_v(20),
			padded(20, 0, 0, 0, rq_description)
		], Pos.BOTTOM_LEFT, Dir.DOWN_RIGHT
	)
	
	var rq_screen = padgrounded(Color.ANTIQUE_WHITE, 20, 20, 40, 40, rq_content)
	
	return padgrounded_hv(Color.BLACK, 20, 60, rq_screen).exec()
```

![2024-10-29@18.16.33.png](https://bitbucket.org/repo/67EkMEx/images/1903026141-2024-10-29@18.16.33.png)

Notice that the variables at the top are exported. This means we can easily pass in other arguments to create different requests, which generate different Wiki pages. An example:

![Screen Shot 2024-11-01 at 15.23.45.png](https://bitbucket.org/repo/67EkMEx/images/1085436933-Screen%20Shot%202024-11-01%20at%2015.23.45.png)

This configuration generates the following image:

![Screen Shot 2024-10-28 at 20.49.59.png](https://bitbucket.org/repo/67EkMEx/images/3829934257-Screen%20Shot%202024-10-28%20at%2020.49.59.png)

### More Examples

More examples can be found on the [examples](https://bitbucket.org/Pilsef/drawing-nl/wiki/Examples) page.