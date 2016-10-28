#### [[com.solarlune.bdxhelper.components.mesh.AsepriteAnim|API#comsolarlunebdxhelpercomponentmesh]]

# AsepriteAnim

[![Aseprite sprite ready for export](https://cloud.githubusercontent.com/assets/4733521/19812808/f1be1c72-9ceb-11e6-99f0-312be4116dbe.png)](https://gfycat.com/TornDapperAmethystgemclam)

*^ Click for quick example video*

The AsepriteAnim component is a sprite animation component, functionally similar to BDX's vanilla [SpriteAnim](https://github.com/GoranM/bdx/wiki/API-SpriteAnim) component. There are a couple of fundamental differences for internal structure, but the main difference is that the AsepriteAnim component provides loading functions to load timing, tags, and animations from [Aseprite](https://www.aseprite.org/)-exported JSON files.

## Workflow

The workflow is fairly simple.

![Aseprite JSON Export Settings](https://cloud.githubusercontent.com/assets/4733521/19812807/f1bb7b2a-9ceb-11e6-90aa-ffc2704c6a50.png)

When exporting a sprite sheet in Aseprite, set it to either horizontal or vertical strip. Check the "JSON Data" checkbox, and set the JSON mode to "Hash". Make sure "Frame Tags" are checked. For simplicity, it's easiest to output the JSON data for the sprite sheet to the same location and with the same name as the sprite sheet (so if you have the Player sheet named `Player.png`, then the JSON data should be `Player.json`).

Unwrap the sprite over your mesh, ensuring that it covers one entire cell and is at the beginning (upper-most and left-most corner of the sheet).

After that, you can load the data into your AsepriteAnim component:

```java
AsepriteAnim ase;

    public void init(){
        ase = new AsepriteAnim(children.get("GuySpr"), 24, 24, true, true);  // Creates the AsepriteAnim component, just as you would a SpriteAnim component
        ase.load("Chara/Chara.json");  // Loads the JSON file - note the path starts from the "android/assets/bdx/textures" folder
        ase.play("Blink");
        components.add(ase);  // Adds the component
    }
```

See the [SpriteAnim](https://github.com/GoranM/bdx/wiki/API-SpriteAnim) component for non-AsepriteAnim-specific functions and fields.

____

<a name="tags" href="#tags">#</a> **tags** - [ArrayListNamed](https://github.com/GoranM/bdx/wiki/API-ArrayListNamed)<Tag>

A list of all Tags loaded in from Aseprite.

____

<a name="load-string" href="#load-string">#</a> **load**(String jsonFileName)

<a name="load" href="#load">#</a> **load**()

Loads the data (animations and tags) using the JSON file name provided. When called, the `load()` function will create an Animation named `All` that equates to the entire animation as displayed in Aseprite. It will also create Animations for each tag in the sprite, named after those tags. Tags will also be read in and added to the `tags` list in the AsepriteAnim component itself. While there can only be one Animation of any given name, there can be multiple Tags with the same name.

This internally uses [Gdx.files.internal](https://libgdx.badlogicgames.com/nightlies/docs/api/com/badlogic/gdx/Files.html#internal-java.lang.String-) (haha). The path needs to be relative to the `assets/bdx/textures` directory, and must include folders past the textures directory. See the example above.

If you don't provide the JSON filename, the function will assume the JSON file sits next to the texture for the GameObject with the same name, but with ".json" at the end. So, for example, you would have something like `android/assets/bdx/textures/Chara/Chara.png` for the spritesheet, and `android/assets/bdx/textures/Chara/Chara.json` for the JSON data file. 

*Note that due to a bug, the argument-less version of the function only works if you're using a version of BDX 0.2.6 or greater (which isn't released yet), or are building BDX yourself and have pulled in the bug-fix on 10/26/16.*

<a name="touchingTags" href="#touchingTags">#</a> **touchingTags**() - [HashSet](http://docs.oracle.com/javase/7/docs/api/java/util/HashSet.html) \<[Tag](#asepriteanimtag)\>

Returns a HashSet of Tags that are currently being touched by the playing animation.

<a name="hitTags" href="#hitTags">#</a> **hitTags**() - [HashSet](http://docs.oracle.com/javase/7/docs/api/java/util/HashSet.html) \<[Tag](#asepriteanimtag)\>

Returns a HashSet of Tags that have just been touched by the playing animation.

<a name="leftTags" href="#leftTags">#</a> **leftTags**() - [HashSet](http://docs.oracle.com/javase/7/docs/api/java/util/HashSet.html) \<[Tag](#asepriteanimtag)\>

Returns a HashSet of Tags that have just stopped being touched by the playing animation.

<a name="touchingTag" href="#touchingTag">#</a> **touchingTag**(String tagName) - bool

Returns whether the tag of the specified name is being touched.

<a name="hitTag" href="#hitTag">#</a> **hitTag**(String tagName) - bool

Returns whether the tag of the specified name was just touched.

<a name="leftTag" href="#leftTag">#</a> **leftTag**(String tagName) - bool

Returns whether the tag of the specified name has just stopped being touched.

_____

## AsepriteAnim.Frame

Extends [Vector2f](https://github.com/GoranM/bdx/wiki/API-Vector2f).

The AsepriteAnim class differs from BDX's SpriteAnim class in that Animations are essentially lists of Vector2fs for SpriteAnim, but consist of lists of *Frames* under AsepriteAnim. Under AsepriteAnim, Animations don't have `fps` fields, but rather the Frames themselves have durations, indicating how long they display for (which mirrors how animations work under Aseprite).

<a name="#index" href="#index">#</a> **index** - int

The frame index of the Frame. Indicates which cell the animation is in in the current row or column.

<a name="#sequence" href="#sequence">#</a> **sequence** - int

The sequence index of the Frame. Indicates which column or row the Frame is in.

<a name="#duration" href="#duration">#</a> **duration** - float

The amount of time in seconds the Frame lasts.

_____

## AsepriteAnim.Tag

Implements [Named](https://github.com/GoranM/bdx/wiki/API-Named).

Represents a tag loaded in from Aseprite. Each Tag has a name, start, and end.

<a name="name" href="#name">#</a> **name** - String

Name of the tag.

<a name="start" href="#start">#</a> **start** - int

Start frame for the Tag.

<a name="end" href="#end">#</a> **end** - int

End frame for the Tag.