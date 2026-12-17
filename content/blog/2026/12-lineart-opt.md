---
title: "Blender LineArt optimizations"
date: 2026-12-16T11:05:10+03:00
tags: ['blender', 'rendering', 'performance']
---

I think I have a talent for accidentally going into random off-tangent topics. For example, the whole reason why
I have been [contributing to Blender](/blog/2022/02/03/Speeding-up-Blender-.obj-export/) since 2022 is partially
[a tweet](https://x.com/zeuxcg/status/1469377995320147972)
by Arseny, and partially because I was building a house at the time.

[{{<imgright src="/img/blog/2026/lineart_43splash.png" width="250px">}}](/img/blog/2026/lineart_43splash.png)
Now, this happened: I was working on
[new FBX exporter](https://projects.blender.org/blender/blender/pulls/166662) _(more about it some other
day, perhaps)_, and while profiling export times on one of the test files, I noticed that something called
"Line Art calculation" was taking up most of export time, and that piqued my interest, and here we are.

### Line Art in Blender

When it comes to "line-oriented, non-photorealistic drawing" in Blender, there seem to be three main things:
- Grease Pencil. This was added back in 2008 (Blender 2.48), and originally was meant for a "scribble little notes over viewport"
  case, i.e. just annotating stuff. And then little by little it became a fully fledged drawing tool
  that is used a lot. Check out [Inklines Across the Spider-Verse](https://www.youtube.com/watch?v=8yHuJLeAAsA) talk from 2023 for example.
- [FreeStyle](https://archive.blender.org/wiki/2015/index.php/Dev:Ref/Release_Notes/2.67/FreeStyle/). This is a separate
  "render engine" type of thing, added in 2013 (Blender 2.67), and it automatically calculates 2D strokes from scene geometry,
  with lots of procedural control in how they get rendered, and possibly composited with the rest of scene, in the end.
- [LineArt](https://developer.blender.org/docs/release_notes/2.93/grease_pencil/) is a Grease Pencil modifier
  that was added in 2021 (Blender 2.93), where similar to FreeStyle, it _generates strokes_, but it is not a separate
  render engine; rather it _produces input_ that can then be used by Grease Pencil. And since 2024 (Blender 4.3),
  grease pencil can be combined with Geometry Nodes for even more procedural control or custom tooling.
  [{{<img src="/img/blog/2026/lineart_727_cutaway.png" width="400px">}}](/img/blog/2026/lineart_727_cutaway.png)

Both FreeStyle and LineArt are calculated on the CPU; the reasons for that are several. They are not a render-time
feature that would work in image space; they generate _actual geometry_, including potentially occluded geometry too.
That generated geometry then can be additionally joined, smoothed, or altered in various other ways, all of which (at least today)
happen on the CPU.

A simplified summary of the calculations it does is:
- Load geometry: go over the objects, gather their vertices, triangles, edges and other relevant data.
- Project: using the active camera, project into clip space and cull irrelevant stuff.
- Build an acceleration structure: divide screen into tiles, bin triangles into tiles. If any tile gets "many"
  triangles, recursively subdivide it (a quad-tree).
- Intersect triangles: while building the tiles, intersect triangles with other triangles, record intersection lines.
- Line occlusion: using the tiles above, figure out which lines are occluded by other triangles, split them
  if they are partially occluded. Here we also record how many surfaces occlude a line,
  so that later on different drawing styles can be applied depending on "occlusion depth".
- Chain lines: find lines that share endpoints, to form longer chains/strips of lines.
- Finally turn the line chains into Grease Pencil strokes.

When shadows are enabled, a very similar process happens from the perspective of the light.

Blender 3.3 (2022) has shipped [performance optimizations to LineArt](https://developer.blender.org/docs/release_notes/3.3/grease_pencil/)
by multi-threading parts of the calculations and simplifying some things.

### Let's speed it up some more then!

The usual: gather several scenes to test on, profile it, see what is slow, decide what to do about it.

I'll just [**link to the pull request**](https://projects.blender.org/blender/blender/pulls/168110) that already
has been merged for upcoming Blender 5.4; the optimizations themselves are nothing fancy or very interesting,
to be honest. Here's their combined result on my test scenes, _excluding_ one scene: <br/>
[{{<img src="/img/blog/2026/lineart_perf.png">}}](/img/blog/2026/lineart_perf.png)

[{{<imgright src="/img/blog/2026/lineart_many_objects_scene.png" width="200px">}}](/img/blog/2026/lineart_many_objects_scene.png)
So this is about 2.5 _times_ faster, quite nice. Why was the above excluding one scene that I made?
Because that scene has _many_ objects that have LineArt applied, _and_ "plz lines on shadow boundaries"
option enabled. It looks like this particular combination was not tested for performance, and had
a quadratic complexity with object count in several places.
[Dawson's First Law of Computing](https://randomascii.wordpress.com/category/quadratic/) strikes again!

> O(n^2) is the sweet spot of badly scaling algorithms: fast enough to
> make it into production, but slow enough to make things fall down once it gets there.

And fixing just that quadratic complexity part is the _most massive_ speedup for this scene:<br/>
[{{<img src="/img/blog/2026/lineart_many_objects_perf.png">}}](/img/blog/2026/lineart_many_objects_perf.png)

So here, it went 40 seconds per frame → half a second per frame, not bad!

Potential lessons might be:

1) Do not try to _guess_ what would be the slowest part or the major possible optimization. Some people
with LineArt code knowledge were under the impression that the acceleration structure build was the main bottleneck,
but that itself is only the 2nd-to-last optimization step in the above charts. Yes, it could be sped up,
but there were way easier and way more important potential speedups elsewhere (e.g. lock contention coming
from other parts of code).
2) Algorithms written for "just a handful" of CPU cores past do not necessarily scale to higher core counts.
Again, this one's kinda obvious! You can very much find that some mutex that was not too bad ten years ago
when your typical machine maybe had 4 threads, now with 16+ threads is actually the bottleneck.

Anyway, I think there are more potential performance optimizations to LineArt, but
[for this PR](https://projects.blender.org/blender/blender/pulls/168110) it felt like "good enough for now"
when the result was faster, _and_ used less memory, _and_ resulted in smaller amount of code.


### Aside: what's the point in a lollum future?

Here at the end of 2026, with all the AI LLM tools _(my proposal: "LLM" should be pronounced "lollum", similar to Gollum)_,
it is a good question "what's the point in doing anything at all?". Seemingly whole applications
can be prompted into existence, with swarms of agents or whatever! And I don't actually know how to proceed
in this new world, or how anything will look like just a year or two from now. Does it even still make
sense for "old" projects (like Blender and others) to exist? I don't know! It is a very strange mix
of curiosity, demotivation, excitement, bewilderment, sadness, anger and confusion. Some days it feels like
going through all five stages of grief at once.

Oh well.

Let's see what happens.
