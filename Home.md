- class Slack: https://parsonsrecursive-sp17.slack.com

OUR VR EQUIPMENT OPTIONS

- honestly, the school has pretty limited VR equipment... if you are doing a VR thesis, you should definitely buy your own headset and equipment
- Samsung GearVR (this is what we'll be using in-class... the school only has 3 of these kits; check these out for up to 24 hours from the ERC in 66 5th Av #N001)
- Google Cardboard (uses your own phone, works with basically any phone; buy a viewer for $10-15 (cardboard) or $30 for a more durable plastic one like the ViewMaster)

***
homework goes below here
***

# WEEK 12 HOMEWORK, due April 28
- read Hamlet on the Holodeck (Janet Murray) ch. 4: "immersion"
    - what is immersion? (pg. 98)
    - according to Murray, what is immersive about the Jurassic Park ride at Universal Studios? (pg.
 107) (https://www.youtube.com/watch?v=dO31qha0gLQ)
    - according to Murray, what is immersive about the barn scene in "The Witness" (1985) with Harrison Ford? (pg.
 121) (https://www.youtube.com/watch?v=vKM0nH6-NnI)

# FINAL DELIVERABLE due May 19... video documentation of your VR project
- example: https://www.youtube.com/watch?v=p0YxzgQG2-E
- 2-5 minute documentation video, with in-VR view + outside webcam view... as you demo, you should narrate aloud:
    - what is the project concept? what questions did you want to investigate via this prototype?
    - what were the problems you faced in prototyping it? did you solve those problems? if so, how?
- upload the video to YouTube or Vimeo, and link to it in the class Slack #general channel
- OTHER RECORDING OPTIONS: use QuickTime; or if everything else fails, have someone else record you on their phone
- MAC OSX USERS: to get desktop audio into OBS, make sure you get the Soundflower plugin
- bonus: incorporate video footage from other playtests (e.g. Playtech?)

***

# WEEK 11 HOMEWORK, due April 21
- iterate on final project
- prepare for playtest!!

***

# WEEK 10 HOMEWORK, due April 14
- iterate on final project, have something ready for classmates to test
- read excerpt from "Narrative As Virtual Reality" by Marie-Laure Ryan, ch. 1: "The Two (And Thousand) Faces of Virtual"... PDF excerpt is in the Slack
    - what is Baudrillard's idea of "simulacrum" and what does it to do to reality? (pg. 29)
    - does Ryan like or dislike Baudrillard's theory? (pg. 34)
    - what is Levy's idea of "virtualization"? (pg. 36-37)
    - does Ryan like or dislike Levy's theory? (pg. 38)

***

# WEEK 9 HOMEWORK, due April 7
- decide on final project
- watch Ways of Seeing pt 2 https://www.youtube.com/watch?v=m1GI8mNU5Sg
    - what is the difference between "naked" and "nude"? (3:55) what do they mean by "nudity is a disguise"? (9:00) (17:54-19:03)
    - what is the hypocrisy of the vanity / mirror? (7:55)
    - they talk about idealism / realism / "unreal" / photographs... what is their point, and do you agree? (15:05-17:05)

## FINAL PROJECT
- do you want to expand on your midterm project, or try a new idea?
- do you want to work in the same group, or try a new group?
- if you want to form a new group with someone else to explore a new idea, that's OK, we're adults, don't take it personally

### IF YOU WANT TO KEEP WORKING ON THE SAME PROJECT:
- did the project work?
- what were the project's strengths and weaknesses?
- what do you want to focus on for the next 6 weeks?
- we will focus more on polish and details
	
### IF YOU WANT TO TRY WORKING IN A NEW GROUP:
- thank your current group, shake hands and smile
- form a new group with another classmate

### IF YOU WANT TO TRY A NEW PROJECT:
- come up with a new (rough) idea by the end of today

### UNITY 5.6 IS RELEASED https://blogs.unity3d.com/2017/03/31/5-6-is-now-available-and-completes-the-unity-5-cycle/
- has new "VideoPlayer" support, great for 360 video (Android not supported yet)
- has new automatic Cardboard / Daydream support, faster optimized performance, no plugins required (but iOS Cardboard not supported yet)
- only upgrade to Unity 5.6 if your entire team agrees to upgrade (or install 5.6 to a separate folder, so you can use multiple versions of Unity)

***

# MIDTERM DELIVERABLE due 3/24, work-in-progress video of VR project
- example: https://www.youtube.com/watch?v=p0YxzgQG2-E
- "proof of concept" 3-5 minute tech demo video, in-VR... as you demo, you should narrate aloud:
    - what is the project concept? what questions did you want to investigate via this prototype?
    - what were the problems you faced in prototyping it? did you solve those problems? if so, how?
    - now what? will you change your project direction? will you abandon it? why? etc.
- upload the video to YouTube or Vimeo, and link to it in the class Slack
- don't edit it, it does not have to be polished and fancy, just upload the documentation
- OTHER RECORDING OPTIONS: use QuickTime; or if everything else fails, have someone else record you on their phone
- MAC OSX USERS: to get desktop audio into OBS, make sure you get the Soundflower plugin

***

# week 6-8 homework
iterate on midterm projects
- March 10: get feedback, hopefully have a starting prototype
- March 17: last round of playtests

***
***

# Photosphere how-to
- you can use other peoples' photospheres (e.g. SphereShare.net, HDR Labs)
   - examples: https://drive.google.com/drive/u/0/folders/0Bx2k1bqMoviiWW9hQ2ktM05zVk0
   - or to download photosphere textures at SphereShare.net, just use a URL like http://sphereshare.net/SphereShareServer/www/spheres/[IMAGE_ID].jpg -- where [IMAGE_ID] is the hexadecimal hash at the end of a sphere's URL, like "ba9687a32a980c104c6a32266ee48fb8"
- or, make your own photosphere using a 360 camera or an app on your phone...

#### step 1: get "Google Street View" photosphere app for your phone

IOS: https://itunes.apple.com/us/app/photo-sphere-camera/id904418768
ANDROID: https://play.google.com/store/apps/details?id=com.google.android.street&hl=en

#### step 2: configure Street View's app settings 
enable "Save To Album" (or "Save to Camera Roll")

#### step 3: make photospheres
http://geojournalism.org/2015/02/create-immersive-photo-experiences-with-google-photo-sphere/
https://support.google.com/maps/answer/6273385?hl=en

#### step 4: e-mail yourself the JPG, or save it Dropbox or Google Photo or whatever

#### step 5: bring the JPG into Unity

#### step 6: in Unity, drag and drop the photosphere textre onto a 3D Sphere gameObject in the Scene tab

#### step 7: configure Sphere material: set sphere's material shader to "Unlit/Photosphere" 
<pre>
// Unlit shader. Simplest possible textured shader.
// - no lighting

Shader "Unlit/Photosphere" {
Properties {
    _MainTex ("Base (RGB)", 2D) = "white" {}
}

SubShader {
    Tags { "RenderType"="Opaque" }
    LOD 100

    // hide the front of a polygon, only show the back of a polygon
    Cull Front
    
    Pass {  
        CGPROGRAM
            #pragma vertex vert
            #pragma fragment frag
            #pragma multi_compile_fog
            
            #include "UnityCG.cginc"

            struct appdata_t {
                float4 vertex : POSITION;
                float2 texcoord : TEXCOORD0;
            };

            struct v2f {
                float4 vertex : SV_POSITION;
                half2 texcoord : TEXCOORD0;
                UNITY_FOG_COORDS(1)
            };

            sampler2D _MainTex;
            float4 _MainTex_ST;
            
            v2f vert (appdata_t v)
            {
                v2f o;
                o.vertex = mul(UNITY_MATRIX_MVP, v.vertex);
                o.texcoord = TRANSFORM_TEX(v.texcoord, _MainTex);
                UNITY_TRANSFER_FOG(o,o.vertex);
                return o;
            }
            
            fixed4 frag (v2f i) : SV_Target
            {
                fixed4 col = tex2D(_MainTex, i.texcoord);
                UNITY_APPLY_FOG(i.fogCoord, col);
                UNITY_OPAQUE_ALPHA(col.a);
                return col;
            }
        ENDCG
    }
}

}
</pre>

#### step 8: put a camera inside the sphere, test in VR, make sure it works

***
***

# week 5 homework
- get in a group of 2-4 and talk about what you'd like to make?
- you have about 2 weeks, this should be a small prototype, the size/scope of 2-3 homework assignments
- the questions you're trying to answer with this prototype:
   - what is your idea exactly? be specific
   - does your idea "work in VR"?
   - do you like working together as a group? do you want to continue for the final?
- once you have a group / plan, make a Slack channel on your class Slack to organize and collaborate, and invite me into it on slack
 
NEXT WEEK, 3/3
- using the 360 camera, photospheres and video

***
***

# WEEK 4, due Feb 24
## watch VR design guidelines from Mike Alger for Google: ["VR Interface Design Pre-Visualisation Methods"](https://www.youtube.com/watch?v=id86HeV-Vb8), be ready to discuss:
- are there any guidelines that strike you as "yes, perfect, this is so on point", and are there any that make you go "uhhhh no that's wrong"?
- he's making an argument for "pre-vis" design methods, e.g. paper prototyping or something, before going into VR... do you think you would paper prototype your VR experiences? why / when / why not?

## build a small simple Gaze interaction prototype, and export to Gear VR
- either add Gaze interaction to a previous prototype (NOT the Veldt assignment), or make a new (small, simple) prototype to test a Gaze interaction
- check out a Gear VR from the Parsons ERC, and test your VR app

### HOW TO BUILD OUT TO GEAR VR 
It is very annoying to setup at first, especially on Windows... but once you get it working, it will work. Be patient and make sure you do every step.

0. On computer, download and install the Java Development Kit (JDK) http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
1. On computer, download and install the Android Studio (1.6 GB) https://developer.android.com/studio/
2. On computer, run the Android Studio at least once to install the Android SDK (~1 GB)... after it finishes, click Configure > SDK Manager, and install the Android 6.0 support too.
3. On phone, enable Developer Mode: go to Settings menu > About, and tap "Build Number" 7 times
4. On phone, enable USB debugging (Settings menu > Developer Options)
5. Plug the phone into your computer
6. On computer, get an Oculus account and generate an OSIG (Oculus Signature) file. https://dashboard.oculus.com/tools/osig-generator/
7. In Unity, put the .OSIG file in **[your_project_folder]\Assets\Plugins\Android\assets\** (you can also have more than 1 OSIG file there, for testing on multiple phones)
8. In Unity, link to Android SDK: go to Edit > Preferences > External Tools, and double-check the Android SDK / JDK file paths at the bottom.
9. In Unity, switch to Android mode: go to File > Build Settings, and set Build Target to Android, with ASTC texture compression. (If you don't have Android Build Target, you must run the Unity installer again, and this time enable the checkbox for Android support)
10. In Unity, turn on VR mode: go to Edit > Projects Settings > Player, scroll to bottom, and enable "Virtual Reality supported" checkbox.
11. In Unity, add at least scene to the build list, make sure your phone is connected, and then click Build And Run. It will hopefully compile a .APK, and send it to the phone. Hopefully it works for you!
12. (optional) on phone, activate Gear VR Developer Mode, which lets you test without using a Gear VR headset. https://developer3.oculus.com/documentation/mobilesdk/latest/concepts/mobile-troublesh-device-run-app-outside/
13. IMPORTANT: In Unity VR, the Main Camera is automatically controlled by head tracking. The HMD orientation will always override your code.

***
***

![](http://mycours.es/gamedesign2016/files/2016/09/Cineorama-1900-1024x726.jpg)

# WEEK 3, due Feb 17
- read ["A Brief History of Virtual Reality"](http://mycours.es/gamedesign2016/presentations/a-brief-history-of-virtual-reality/), and watch the videos too, they're pretty cool!! stuff that we'll discuss next week:

        - is cave painting / panorama / large-format painting ACTUALLY part of a tradition of VR?
        - is Disneyland a virtual reality? agree or disagree? why or why not?
        - moving images like scrolling panoramas / 3D movies / sensoramas == dignified respected art form? not really?... what do you think prevented wider adoption of those technologies?

- in Unity, build a *simple* non-VR "first person" mouse-look prototype inspired by one of the precedents from the Brief History of VR reading

        - up to you whether you want to add more interactions, but just standing there and "looking" around the scene is enough
        - what is interesting about a first person perspective?
        - how have people throughout history experienced perspective / embodiment in art?

***

***


![](http://lauren6thsje.weebly.com/uploads/2/3/0/2/23022772/5965716_orig.jpg)

# WEEK 2, due Feb 10
- read The Veldt by Ray Bradbury http://www.veddma.com/veddma/Veldt.htm ... be ready to discuss:
   - this story was published in 1950; what was the popular technology of the 1950s? why are we reading it now?
   - why is it called a Nursery? how do you program the Nursery?
   - why does the story focus on a veldt? why not the arctic, or a desert? why do you think the author used a veldt?
   - what do you think is the point of the story?
- exercise: build a 3D "veldt" in Unity
   - research what a veldt looks like, maybe google image search it?
   - create a virtual veldt in Unity, using the [Terrain tool](https://docs.unity3d.com/Manual/script-Terrain.html) (hint: to get grass and trees, go to Assets > Import Package > Environment ... you can get additional free 3D assets on the [Unity Asset Store](https://www.assetstore.unity3d.com))
   - add 3 sentences / quotes from the story to your scene, in the form of [Text UI objects on worldspace Canvas](https://www.youtube.com/watch?v=OD-p1eMsyrU) (e.g. floating text, floating in your world, as if it were a sign or poster)
   - import a [custom font](https://docs.unity3d.com/Manual/class-Font.html) for your Text UI, get fonts at dafont.com
   - add fog (check the bottom of the ["Lighting" tab in Unity](http://docs.unity3d.com/Manual/GlobalIllumination.html) )
   - OPTIONAL: make a custom skybox [video tutorial HERE](https://www.youtube.com/watch?v=QT-6u6NLaus)
   - OPTIONAL: go to freesound.org, find a good diegetic ambient sound to fit with your scene (e.g. the sound of wind, grass, trees, a lion growling...) and add it to your world






***
***

# WEEK 1, due Feb 3rd
- from now on, bring a laptop to class
- install the latest Unity (v5.5) on your laptop; **MAKE SURE YOU INSTALL THE ANDROID BUILD TARGET, WE WILL NEED IT LATER FOR GEARVR**
- sign-up to the class Slack (link at the top)

![](http://www.lcarscom.net/holodeck1.gif)

- watch Star Trek The Next Generation episode 1x15 “11001001” (available on Netflix, Hulu, and the "internet")
- be prepared to discuss the following questions:
     - what is the holodeck? 
     - how are holodeck programs created?
     - what are the apparent limitations of the holodeck?
     - what details "immerse" the younger white guy (Riker) into the experience?
     - what makes the humans suspicious of the holodeck?

