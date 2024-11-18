## A registration UI

![capture-2024-11-2@10.5.43.png](https://bitbucket.org/repo/67EkMEx/images/1408661887-capture-2024-11-2@10.5.43.png)

```
extends FnGu

class_name FnGuForm

func exec():
	
	var make_rq_textfield = func(string) :
		
		var rq_box = padgrounded_a(Color.DIM_GRAY, 2,
			box(Color.GHOST_WHITE, Vector2(250, 32))
		)
		
		return chained_rq(
			[
				tinted(Color.BLACK, textd(string)),
				space_v(6),
				rq_box
			]
		)
	
	var rq_textfields = chained_rq(
		[
			make_rq_textfield.call("First Name"),
			make_rq_textfield.call("Last Name"),
			make_rq_textfield.call("Email Address")
		],
		Pos.BOTTOM_LEFT * 1.3,
		Dir.DOWN_RIGHT
	)
	
	var rq_button = decorated(
		[
			padgrounded_hv(Color.ROYAL_BLUE, 20, 10),
			padgrounded_a(Color.BLACK, 3)
		],
		scaled(2, textd("Sign Up"))
	)
	
	var rq_content = chained_rq(
		[rq_textfields, space_v(40), rq_button],
		Pos.BOTTOM_MIDDLE, Dir.DOWN
	)
	
	return decorated(
		[
			padgrounded_hv(Color.FLORAL_WHITE, 20, 80),
			padgrounded_a(Color.BLACK, 10),
		], rq_content
	).exec()

```


### An RPG text box

![capture-2024-11-2@11.37.4.png](https://bitbucket.org/repo/67EkMEx/images/233147902-capture-2024-11-2@11.37.4.png)


```
extends FnGu

class_name FnGuRpgTextBox

@export var text = "I hear there are GHOSTS in the graveyard!"

func exec():
	
	var rq_text = textd_multiline(
		text,
		18
	)
	
	var rq_box = decorated(
		[
			bordered(Color.WHITE, 1),
			bordered(Color.BLACK, 1),
			bordered(Color.WHITE, 1),
			cornered(Color.WHITE, 4, 4),
			with(rq_text, Pos.TOP_LEFT, Dir.DOWN_RIGHT, Vector2(8,8)),
			scaled(4)
		],
		box(Color.BLACK, Vector2(160 - 6, 48 - 6))
	)
	
	return rq_box.exec()
```


### A character selection screen

![capture-2024-11-3@10.59.50.png](https://bitbucket.org/repo/67EkMEx/images/3345323190-capture-2024-11-3@10.59.50.png)

```
extends Fn

class_name FnGu

@export var tex_animal_selected = load("res://tex/animals/pelican.png")

func exec():
	
	var arr_tex_animals = load_pngs_at("res://tex/animals/")
	
	var arr_rq_animals = []
	for tex_animal in arr_tex_animals:
		var rq_animal = get_rq_animal(tex_animal, tex_animal_selected)
		arr_rq_animals.append(rq_animal)
	
	var rq_animals = chained_rq_2d(arr_rq_animals, 5)
	
	var name = tex_animal_selected.resource_path.get_file().get_basename()
	var rq_portrait = decorated(
		[
			scaled(3),
			padgrounded_hv(Color.DEEP_SKY_BLUE, 10, 20),
			bordered(Color.WHITE, 4),
			with(textd(name), Pos.BOTTOM_MIDDLE, Dir.DOWN, Vector2(0,10))
		], 
		img(tex_animal_selected)
	)

	var rq_content_lower = chained_rq(
		[rq_animals, space_h(20), rq_portrait],
		Pos.RIGHT_MIDDLE, Dir.RIGHT
	)
	
	var rq_content_upper = scaled(1.5, textd("CHOOSE YOUR CHARACTER!"))

	var rq_content = chained_rq(
		[rq_content_upper, space_v(10), rq_content_lower],
		Pos.BOTTOM_MIDDLE, Dir.DOWN
	)

	return decorated(
		[
			scaled(2),
			padgrounded_hv(Color.BLACK, 40, 50)
		],
		rq_content
	).exec()

static func get_rq_animal(tex_char, tex_char_selected):	
	var color_primary
	var color_secondary

	if (tex_char == tex_char_selected):
		color_primary = Color.SKY_BLUE
		color_secondary = Color.WHITE
	else:
		color_primary = Color.YELLOW_GREEN
		color_secondary = Color.DARK_GREEN
		
	return decorated(
		[
			padgrounded_a(color_primary, 8),
			padgrounded_a(color_secondary, 4),
			padded_a(8)
		],
		img(tex_char)
	)
		

static func load_pngs_at(path:String):
	var dir = DirAccess.open(path)
	if !dir:
		return []
		
	var arr = []

	for file in dir.get_files():
		if file.ends_with(".png"):
			arr.append(load(path + file))
	
	return arr
```