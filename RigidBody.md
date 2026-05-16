# In Godot, You Can Apply Physics To An Object Using A RigidBody Node
* To do so, you first need to give a rigidbody node
* Then you need to give it a shape node as a child
> * There are a few ways to do this, but CollisionShape2D is one such way
> * Using it, you can choose a collision shape and drag the red dot(s) provided to change the collision area
> * An IMPORTANT note though is that when you drag a red dot around, you are modifying the collision's shape which means that if you do not want the original to be affected if it is changed in a copied instance, then you need to do the following:
> > 1. Go to inspector after selecting the collision shape
> > 2. Select the shape portion to the see the dropdown menu
> > 3. Click on "Resource"
> > 4. Check the box next to "Local to Scene"
> > 5. Cave the scene
* This does not give it an image though, so you can then make a visual node to make it visible
> * For testing, you can make a ColorRect node to dislpay a rectangle/square of a single color