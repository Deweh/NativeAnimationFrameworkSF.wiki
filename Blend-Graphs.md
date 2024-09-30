## Intro & Terminology

NAF Blend Graphs allow you to dynamically combine together multiple animations at runtime. It can make for much more varied & interesting animations than simple loops. You'll see the word "Pose" used a lot in this article, which might be a bit confusing since we're talking about animations, not static poses. However, under the hood, everything is actually just a pose that's constantly changing, the same way videos are just a collection of still frames that are constantly changing.

With that in mind, let's get into the bread and butter of how to make a Blend Graph. First off, you'll need a few animations made and ready, at least 2 to actually see any effect.

# Nodes (v1.2.0)

## Full Animation

Plays the animation stored in `<File>`. The path starts from the `Starfield/Data/NAF` folder. i.e. for an animation stored at `Starfield/Data/NAF/CustomAnim.glb` you would just put `CustomAnim.glb`

The `<Sync ID>` is used when multiple actors are synchronized using NAF's sync command or the `SyncAnimations` function. For example, if a Full Animation in one graph has a `<Sync ID>` of 2, and a Full Animation in another graph has a `<Sync ID>` of 2, those two animations will have their times synchronized when NAF's sync command/`SyncAnimations` function is used.

`<Speed Modifier (Optional)>` allows you to modify the playback speed of this animation. A value of 0.0 would be normal speed, 1.0 would be double speed, -1.0 would pause the animation, and values less than -1.0 would play it in reverse.

## Smoothed Random Value

Generates a random value between 0.0 and 1.0 every `<Delay>` seconds, smoothly transitioning from one value to the next over `<Smooth Duration>` seconds. The new value is always within `<Differential>` of the old value.

It will try to keep the value away from the edges (0.0 and 1.0) to avoid getting stuck at one end. The `<Edge Threshold>` determines how "bouncy" the edges are. A high `<Edge Threshold>` will push the value away from the edges more aggressively.

The `<Sync ID>` is used when multiple actors are synchronized using NAF's sync command or the `SyncAnimations` function. For example, if a Smoothed Random Value in one graph has a `<Sync ID>` of 2, and a Smoothed Random Value in another graph has a `<Sync ID>` of 2, those two will have their output values synchronized when NAF's sync command/`SyncAnimations` function is used.

Note: `<Delay>` and `<Smooth Duration>` do not overlap. The `<Delay>` will only start once `<Smooth Duration>` has finished.

## Blend Space 1D

Blends together `<Pose 1>` and `<Pose 2>`, using `<Value Input>` to determine the ratio of the blend. A ratio of 0.0 would only output `<Pose 1>`, while a ratio of 1.0 would only output `<Pose 2>`.

## Additive Blend

Blends `<Additive Pose>` into `<Full Pose>` additively, using `<Value Input>` to determine the strength of the blend. A strength of 0.0 would only output `<Full Pose>`, while a strength of 1.0 would output `<Additive Pose>` added completely to `<Full Pose>`.

An additive pose comes from an animation that was exported from Blender with the "Additive Animation" option enabled. Additive animations are relative to the skeleton rest pose, and only work properly when blended in using an Additive Blend node.

i.e. if you have a T-Pose and move the head forward slightly and export that as an Additive Animation, if you then additively blend that into any full pose with a strength of 1.0, the head will be moved forward that same amount.

This is useful for adding variety to an animation without having to edit the base animation itself.

## Fixed Value

Always outputs `<Value>`.

## Variable

This is a special node that allows you to change values in your Blend Graph from in-game Papyrus scripts. By default, this will output the `<Default Value>` until modified by a Papyrus script. `<Name>` is case-insensitive, and has to be unique (two Variable nodes in the same graph cannot have the same `<Name>`, or else they won't work properly.)

The `<Name>` also doubles as this node's `<Sync ID>`. It will automatically sync to Variable nodes with the same name on other actors when using the sync command or `SyncAnimations` function.

## Limit Rate-of-Change

Limits the rate-of-change of `<Value Input>` using `<Rate-of-Change/s>`. i.e. if `<Value Input>` is at 10, then changes to 100, and `<Rate-of-Change/s>` is set to 30, this node's `<Value Output>` will smoothly transition from 10 to 100 over 3 seconds.

## Transform Range

Transforms the range of `<Value Input>` from `<Old Min>` - `<Old Max>` to `<New Min>` - `<New Max>`. i.e. if `<Value Input>` is 0.5, `<Old Min>` is 0, `<Old Max>` is 1, `<New Min>` is 0, and `<New Max>` is 100, then `<Value Output>` will be 50.

`<Value Output>` is clamped, so the result will never be smaller than `<New Min>` or larger than `<New Max>`

## Actor

This is what you should connect your final result to. The `<Input Pose>` given to this node will be outputted to the actor. Every blend graph must have exactly one Actor node.

# Nodes (In-Development/Unreleased)

The following nodes are not yet in any full release of NAF, but are documented here for future reference.

## IK Two-Bone Adjust

Applies two-bone IK (inverse kinematics) to a chain of three bones. This is intended for adjusting hand/feet placement. `<Start Bone>`, `<Mid Bone>`, and `<End Bone>` are the names of the three bones that should be treated as an IK chain.

`<Mid Axis X>`, `<Mid Axis Y>`, and `<Mid Axis Z>` define the mid bone's bend axis - a positive rotation on this axis should make the limb open. For example, if targeting the arm and rotating the elbow joint in the negative direction on the Z axis makes the arm open, then `<Mid Axis X>` would be 0, `<Mid Axis Y>` would be 0, and `<Mid Axis Z>` would be -1.