# Use the app

To run this application you need the Java Runtime Environment >= Java 8 installed.

Go to `File -> Open` and select some image file. Now you can draw a polygon around your image. When you are finished with drawing your polygon around your Image, go to `File -> Export Polygon` and save it as a new file. Enter a filename.

Open the file with a text editor of your choice and voilà, the last line represents the float array with your vertices. The values are stored in the format from 0 - 1, where 1/1 is the width/height and 0/0 is the bottom left corner of your image.

![No image found](https://imagr.eu/up/MIIrO_example.png)

Now you can put this array into your code and multiply the values with the dimension your polygon has in your game.

```
float vertices = new float[]{0.18035f, 0.85395f, ....});

...

public float[] getVertices(float width, float height) {
   float[] tmpV = new float[vertices.length];
   for (int i = 0; i < vertices.length; i++) {
      if (i % 2 == 0) {
         tmpV[i] = vertices[i] * width;
      } else {
         tmpV[i] = vertices[i] * height;
      }
   }
   return tmpV;
}

...

Polygon polygon = new Polygon(getVertices(width, height));

```

**IMPORTANT:** The polygon **MUST** be drawn in **COUNTER CLOCKWISE** direction for use of collision detection. See [Intersector.overlapConvexPolygons](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/math/Intersector.html#overlapConvexPolygons-com.badlogic.gdx.math.Polygon-com.badlogic.gdx.math.Polygon-com.badlogic.gdx.math.Intersector.MinimumTranslationVector-). Otherwise the minimum translation vector returns false values and glitches appear.