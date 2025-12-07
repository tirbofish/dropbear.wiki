This guide is aimed to help you create a basic Player in the eucalyptus-editor. 

## Create a Player entity
### Source your player model
The first thing you would want to have your project ready and opened up in the eucalyptus-editor. 

Next, find a good model. It is a good idea to have a player model that will show you the correct direction. For me, I chose maxwell_the_cat.glb as my model of choice. I sourced my model from [Sketchfab](https://sketchfab.com/3d-models/maxwell-the-cat-dingus-2ca7f3c1957847d6a145fc35de9046b00). Just make sure you choose the .glb format. 

Next, let's import the model into eucalyptus. Drag the model into your `{project_dir}/resources/models`. The editor should automatically repopulate the asset tree. 

### Create a new entity

<img width="437" height="401" alt="image" src="https://github.com/user-attachments/assets/19e30a36-7047-46b5-af72-ef9e76087290" />

Right click on your root node/scene and click on "New Empty Entity". You can also choose an existing entity and create a child entity with that, but it is recommended to keep everything separate and as their own entities. 

<img width="444" height="381" alt="image" src="https://github.com/user-attachments/assets/12665b1a-0aa4-45aa-9c36-10680f95392c" />

Now give it a name. I just named it "cat" but do whatever you wish. 

Next, right click on your new entity and add a new MeshRenderer component. 

<img width="565" height="609" alt="image" src="https://github.com/user-attachments/assets/034dda55-7a17-429b-b725-3b169c34f559" />

Now, expand your "Model" subtab and load your new model instead of the default cube. 

<img width="1793" height="1338" alt="image" src="https://github.com/user-attachments/assets/9c4cd1fd-fc93-496d-85f5-bc42adac916e" />

<img width="590" height="437" alt="image" src="https://github.com/user-attachments/assets/6d0c2c9b-2314-446b-a72b-2c5f69584077" />

And now you might want to take a look at your model. Zoom out and take a look at the new model. 

<img width="1215" height="790" alt="image" src="https://github.com/user-attachments/assets/2132a88a-01d7-4a31-9765-90542b98cc61" />

This is weird, the model is rotated the wrong way, by exactly -90 degrees yaw. Let's rotate this. 

Now, you might be stumped with the local rotation and the world rotation. This is probably the best explanation:
- Local Transform is the transform (position, rotation, scale) that only affects the model itself. 
- World Transform is the transform that affects the entity and the children of the entity. 

If I had an entity called `cat`, and `wizard_hat` is a child of the entity, a local rotation to `cat` by pos.x+1.0 moves the only the model by 1.0. A world rotation to `cat` by pos.x+1.0 moves both the `cat` and `wizard_hat` by 1.0. 

Back to our project, `cat` needs to be rotated locally by -90.0 degrees yaw to be upright. 

<img width="1902" height="1118" alt="image" src="https://github.com/user-attachments/assets/fbfcd609-09ab-4636-a59b-c19bfe2831f6" />

Look at how cute he looks!

We need a camera and a script attached to our player. The Viewport Camera is only for the viewport and is not allowed to be used as our initial camera. 

Let's add two new components: `Script` and `Camera3D`. 

<img width="325" height="224" alt="image" src="https://github.com/user-attachments/assets/224572eb-2625-4de7-9ef8-1135b7fd416b" />

This should be all the things that your `cat` entity must have. 

### Setting the camera settings

<img width="1552" height="532" alt="image" src="https://github.com/user-attachments/assets/e71b079b-4074-4fd4-86ab-185c79029ccf" />

When your game loads, you want to have an initial camera to use. Click on `Set as initial camera` to set it as the initial camera. 

### Adding tags to script

eucalyptus-editor does scripting differently compared to other game engines: We attach a tag in the form of a word, string, anything really. This is reflected during runtime, where a Kotlin manifest file is created (with the usage of the `magna-carta` parser). 

Add a tag to your entity, in this case I will call it `player`. 

<img width="553" height="233" alt="image" src="https://github.com/user-attachments/assets/e2e890c5-0f6e-4e4e-97ee-1e426b5d6bc1" />

And that's it. Just remember that word for later (you will easily remember it). Let's script our player.  

## Open your project in IntelliJ

eucalyptus-editor recommends that you use the JetBrains IntelliJ IDEA (Community or Ultimate) for the best Kotlin support, however anything works if you are comfortable with it. For this guide, I will be using IntelliJ IDEA Ultimate. 

Load it up in the IDE. You might come across an issue about the lack of libraries. To solve this, just find the location of the editor and copy over the .dll and the .dll.lib (or the library for your own operating system) to `{project_dir}/libs`. 

<img width="2255" height="1431" alt="image" src="https://github.com/user-attachments/assets/9f70a015-3095-4aca-9640-4a764232f5cd" />

Your IDE might look like this. Open up `src/commonMain/kotlin/{project}/Script.kt` after it is ready. 

Take a look at 
```kotlin
@Runnable(["tag1", "tag2"])
```

This determines the tags that are linked to your entities. Change it up so it uses your newly created `player` tag. 
```kotlin
@Runnable(["player"])
```

Okay, now if you want to, change up the class information. That's what I'm going to do. 
```kotlin
package com.tirbofish.sampleproject

import com.dropbear.DropbearEngine
import com.dropbear.Runnable
import com.dropbear.System

@Runnable(["tag1", "tag2"])
class Player: System() {
    override fun load(engine: DropbearEngine) {
        println("I have awoken")
    }

    override fun update(engine: DropbearEngine, deltaTime: Float) {
        println("Updating!")
    }

    override fun destroy(engine: DropbearEngine) {
        println("I have fallen")
    }
}
```

Perfect. Let's start on our editing. 

```kotlin
    override fun update(engine: DropbearEngine, deltaTime: Float) {
        val currentEntity = this.currentEntity ?: return
    }
```
Adding this line gives us the current entity. `this.currentEntity` returns a nullable EntityRef. To deal with the nullable part, we use the [elvis operator](https://www.baeldung.com/kotlin/elvis-operator). This makes it a proper EntityRef, and returns from our update function if there is an issue (there should not be). You can also throw an Exception if you also want to do that instead. 

