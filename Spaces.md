There are three important spaces in GoFish. Any value in the system (theoretically) belongs to one and only one of these spaces: data, underlying, and display.

Data space is just any data in a dataset that someone is passing around. This data then gets elaborated and underlying space is constructed. 

Underlying space is kept track as an explicit internal data structure that represents the types and domains of every subspace of the graphic. This is constructed during scale resolution and is used to determine what kinds of axes and legends to draw by default.

Finally, values are rendered to display space after being modified by coordinate transforms.


A couple interesting things here. One is that layout happens in both underlying and display space. In underlying space, layouts need to tell the system how to resolve their child spaces in the underlying space structure. In display space they actually place stuff, which can then be modified by a parent coordinate transform.

The other interesting thing is that shape dimensions can be embedded in underlying space, which affects how they are transformed by a coordinate transform. This is motivated by the fact that a shape can sometimes be 0D, 1D, or 2D depending on its situation. (0D) In a scatter chart, the dots should only be repositioned, not warped, by a coordinate transformation. (1D) In a lollipop chart, they should be rotated and repositioned but not warped. (2D) In a rose chart, they should be warped completely by the space.

Whether or not a dimension gets embedded seems to depend on if that dimension is embedded into underlying space or seen as an aesthetic value. We are still figuring out how to make this process of embedding intuitive and predictable for end-users.

## Underlying Space
Underlying Space is a generalization of scales. Scales are basically mappings from underlying space to display space.

After looking at how Observable Plot and the Atom grammar do scale inference, we realized that it looks a heck of a lot like a type inference/resolution algorithm. The user can specify domains, ranges, and scale types. But marks, encoding channels, and data types constrain what scales are allowable.

Of course, these existing systems weren’t designed for recursive operators or with an eye towards how type inference works, so they feel a bit ad hoc. I think we can do better.

Our approach will be to take inspiration from bidirectional typing, propagating “scale” (really “underlying space”) information locally from all sources of constraints. This should hopefully lead to a more structured and more powerful resolution algorithm while maintaining good performance.