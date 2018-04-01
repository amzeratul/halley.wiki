# Overview

A Render Context is an abstraction that configures how you're going to perform rendering. It can be passed around, and is immutable, however you can create modified versions of it with the **with()** family of methods. To actually draw with a given context, you can use the **bind()** method.

# Methods

## with (Camera)


# Example
```c++
void MyStage::onRender(RenderContext& context) const
{
	auto screenCam = Camera(Vector2f(currentResolution) * 0.5f);

	context.with(screenCam).bind([&](Painter& painter)
	{
		painter.clear(Colour(0, 0, 0, 1.0f));
		Sprite()
			.setImage(getResources(), "test.png")
			.setPos(Vector2f(currentResolution) * 0.25f)
			.draw(painter);
	});
}
```