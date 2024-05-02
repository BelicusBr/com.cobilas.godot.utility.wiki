2D Physics Class
| Methods | Description |
|---|---|
| static bool [RayCastCircle(Camera2D, Vector2, float, CollisionObject2D[], uint, out Hit2D)](#raycastcirclecamera2d-vector2-float-collisionobject2d-uint-out-hit2d) | Creates a collision circle to return a first collision. |
| static bool [RayCastAllCircle(Camera2D, Vector2, float, CollisionObject2D[], uint, List<Hit2D>)](#raycastallcirclecamera2d-vector2-float-collisionobject2d-uint-listhit2d) | Creates a collision circle to return a list of collisions. |
| static bool [RayCastBox(Camera2D, Vector2, Vector2, CollisionObject2D[], uint, out Hit2D)](#raycastboxcamera2d-vector2-vector2-collisionobject2d-out-hit2d) | Create a collision box to return a first collision. |
| static bool [RayCastAllBox(Camera2D, Vector2, Vector2, CollisionObject2D[], uint, List<Hit2D>)](#raycastallboxcamera2d-vector2-vector2-collisionobject2d-listhit2d) | Create a collision box to return a collisions list. |
| static bool [RayCastHit(Camera2D, Vector2, CollisionObject2D[], uint, out Hit2D)](#raycasthitcamera2d-vector2-collisionobject2d-uint-out-hit2d) | Creates a collision point to return a first collision. |
| static bool [RayCastHitAll(Camera2D, Vector2, CollisionObject2D[], uint, List<Hit2D>)](#raycasthitallcamera2d-vector2-collisionobject2d-listhit2d) | Creates a collision point to return a list of collisions. |
| static bool [RayCast(Camera2D, Vector2, Vector2, CollisionObject2D[], uint, out RayHit2D)](#raycastcamera2d-vector2-vector2-collisionobject2d-uint-out-hit2d) | Creates a ray that returns a collision. |

## RayCastCircle(Camera2D, Vector2, float, CollisionObject2D[], uint, out Hit2D)
##### Description
Creates a collision circle to return a first collision.
##### Parameter:Camera2D camera
The camera that is used in the scene.
##### Parameter:Vector2 mousePosition
A screen position.
##### Parameter:float radius
The radius that the spherical collider will have.
##### Parameter:CollisionObject2D[] exclude
A list of colliders that will be ignored.
##### Parameter:uint collisionLayer
And the target layer of the collider.
##### Parameter:out Hit2D hit
Returns a `Hit2D` object that contains the collision information.
##### Return
Returns a Boolean value indicating whether the collision occurred.
##### Overload
`static bool RayCastCircle(Camera2D, Vector2, float, out Hit2D)`<br>
`static bool RayCastCircle(Camera2D, Vector2, float, uint, out Hit2D)`<br>
`static bool RayCastCircle(Camera2D, Vector2, float, CollisionObject2D[], out Hit2D)`
```c#
public static void MainTest() {
    Camera2D cam = SceneManager.CurrentSceneNode.GetNode<Camera2D>(nameof(Camera2D));
    Vector2 mousePosition = InputKeyBoard.MousePosition;
    CollisionObject2D[] exclude = new CollisionObject2D[] {
        ignoreCol1,
        ignoreCol2
        ignoreCol3
    }
    if (Physics2D.RayCastCircle(cam, mousePosition, 25f, exclude, 2U, out Hit2D hit)) {
        GD.Print(hit.ID);
        GD.Print(hit.RID);
        GD.Print(hit.Collision);
        GD.Print(hit.MetaData);
        GD.Print(hit.Name);
    }
}
```
## RayCastAllCircle(Camera2D, Vector2, float, CollisionObject2D[], uint, List&lt;Hit2D&gt;)
##### Description
Creates a collision circle to return a list of collisions.
##### Parameter:Camera2D camera
The camera that is used in the scene.
##### Parameter:Vector2 mousePosition
A screen position.
##### Parameter:float radius
The radius that the spherical collider will have.
##### Parameter:CollisionObject2D[] exclude
A list of colliders that will be ignored.
##### Parameter:uint collisionLayer
And the target layer of the collider.
##### Parameter:List<Hit2D> list
Fills an empty list with a list of collisions.
##### Return
Returns a Boolean value indicating whether the collision occurred.
##### Overload
`static bool RayCastAllCircle(Camera2D, Vector2, float, List<Hit2D>)`<br>
`static bool RayCastAllCircle(Camera2D, Vector2, float, uint, List<Hit2D>)`<br>
`static bool RayCastAllCircle(Camera2D, Vector2, float, CollisionObject2D[], List<Hit2D>)`
```c#
public static void MainTest() {
    Camera2D cam = SceneManager.CurrentSceneNode.GetNode<Camera2D>(nameof(Camera2D));
    Vector2 mousePosition = InputKeyBoard.MousePosition;
    List<Hit2D> list = new List<Hit2D>();
    CollisionObject2D[] exclude = new CollisionObject2D[] {
        ignoreCol1,
        ignoreCol2
        ignoreCol3
    }
    if (Physics2D.RayCastAllCircle(cam, mousePosition, 25f, exclude, 2U, list)) {
        foreach(var hit in list) {
            GD.Print(hit.ID);
            GD.Print(hit.RID);
            GD.Print(hit.Collision);
            GD.Print(hit.MetaData);
            GD.Print(hit.Name);
        }
    }
}
```
## RayCastBox(Camera2D, Vector2, Vector2, CollisionObject2D[], out Hit2D)
##### Description
Create a collision box to return a first collision.
##### Parameter:Camera2D camera
The camera that is used in the scene.
##### Parameter:Vector2 mousePosition
A screen position.
##### Parameter:Vector2 size
This will be the size of the square.
##### Parameter:CollisionObject2D[] exclude
A list of colliders that will be ignored.
##### Parameter:uint collisionLayer
And the target layer of the collider.
##### Parameter:out Hit2D hit
Returns a `Hit2D` object that contains the collision information.
##### Return
Returns a Boolean value indicating whether the collision occurred.
##### Overload
`static bool RayCastBox(Camera2D, Vector2, Vector2 out Hit2D)`<br>
`static bool RayCastBox(Camera2D, Vector2, Vector2, uint, out Hit2D)`<br>
`static bool RayCastBox(Camera2D, Vector2, Vector2, CollisionObject2D[], out Hit2D)`
```c#
public static void MainTest() {
    Camera2D cam = SceneManager.CurrentSceneNode.GetNode<Camera2D>(nameof(Camera2D));
    Vector2 mousePosition = InputKeyBoard.MousePosition;
    CollisionObject2D[] exclude = new CollisionObject2D[] {
        ignoreCol1,
        ignoreCol2
        ignoreCol3
    }
    if (Physics2D.RayCastBox(cam, mousePosition, Vector2.One * 25f, exclude, 2U, out Hit2D hit)) {
        GD.Print(hit.ID);
        GD.Print(hit.RID);
        GD.Print(hit.Collision);
        GD.Print(hit.MetaData);
        GD.Print(hit.Name);
    }
}
```
## RayCastAllBox(Camera2D, Vector2, Vector2, CollisionObject2D[], List&lt;Hit2D&gt;)
##### Description
Create a collision box to return a collisions list.
##### Parameter:Camera2D camera
The camera that is used in the scene.
##### Parameter:Vector2 mousePosition
A screen position.
##### Parameter:Vector2 size
This will be the size of the square.
##### Parameter:CollisionObject2D[] exclude
A list of colliders that will be ignored.
##### Parameter:uint collisionLayer
And the target layer of the collider.
##### Parameter:List<Hit2D> list
Fills an empty list with a list of collisions.
##### Return
Returns a Boolean value indicating whether the collision occurred.
##### Overload
`static bool RayCastAllBox(Camera2D, Vector2, Vector2 List<Hit2D> list)`<br>
`static bool RayCastAllBox(Camera2D, Vector2, Vector2, uint, List<Hit2D> list)`<br>
`static bool RayCastAllBox(Camera2D, Vector2, Vector2, CollisionObject2D[], List<Hit2D> list)`
```c#
public static void MainTest() {
    Camera2D cam = SceneManager.CurrentSceneNode.GetNode<Camera2D>(nameof(Camera2D));
    Vector2 mousePosition = InputKeyBoard.MousePosition;
    List<Hit2D> list = new List<Hit2D>();
    CollisionObject2D[] exclude = new CollisionObject2D[] {
        ignoreCol1,
        ignoreCol2
        ignoreCol3
    }
    if (Physics2D.RayCastAllBox(cam, mousePosition, Vector2.One * 25f, exclude, 2U, list)) {
        foreach(var hit in list) {
            GD.Print(hit.ID);
            GD.Print(hit.RID);
            GD.Print(hit.Collision);
            GD.Print(hit.MetaData);
            GD.Print(hit.Name);
        }
    }
}
```
## RayCastHit(Camera2D, Vector2, CollisionObject2D[], uint, out Hit2D)
##### Description
Creates a collision point to return a first collision.
##### Parameter:Camera2D camera
The camera that is used in the scene.
##### Parameter:Vector2 mousePosition
A screen position.
##### Parameter:CollisionObject2D[] exclude
A list of colliders that will be ignored.
##### Parameter:uint collisionLayer
And the target layer of the collider.
##### Parameter:out Hit2D hit
Returns a `Hit2D` object that contains the collision information.
##### Return
Returns a Boolean value indicating whether the collision occurred.
##### Overload
`static bool RayCastHit(Camera2D, Vector2 out Hit2D)`<br>
`static bool RayCastHit(Camera2D, Vector2, uint, out Hit2D)`<br>
`static bool RayCastHit(Camera2D, Vector2, CollisionObject2D[], out Hit2D)`
```c#
public static void MainTest() {
    Camera2D cam = SceneManager.CurrentSceneNode.GetNode<Camera2D>(nameof(Camera2D));
    Vector2 mousePosition = InputKeyBoard.MousePosition;
    CollisionObject2D[] exclude = new CollisionObject2D[] {
        ignoreCol1,
        ignoreCol2
        ignoreCol3
    }
    if (Physics2D.RayCastHit(cam, mousePosition, exclude, 2U, out Hit2D hit)) {
        GD.Print(hit.ID);
        GD.Print(hit.RID);
        GD.Print(hit.Collision);
        GD.Print(hit.MetaData);
        GD.Print(hit.Name);
    }
}
```
## RayCastHitAll(Camera2D, Vector2, CollisionObject2D[], List&lt;Hit2D&gt;)
##### Description
Creates a collision point to return a list of collisions.
##### Parameter:Camera2D camera
The camera that is used in the scene.
##### Parameter:Vector2 mousePosition
A screen position.
##### Parameter:CollisionObject2D[] exclude
A list of colliders that will be ignored.
##### Parameter:uint collisionLayer
And the target layer of the collider.
##### Parameter:List<Hit2D> list
Fills an empty list with a list of collisions.
##### Return
Returns a Boolean value indicating whether the collision occurred.
##### Overload
`static bool RayCastHitAll(Camera2D, Vector2 List<Hit2D> list)`<br>
`static bool RayCastHitAll(Camera2D, Vector2, uint, List<Hit2D> list)`<br>
`static bool RayCastHitAll(Camera2D, Vector2, CollisionObject2D[], List<Hit2D> list)`
```c#
public static void MainTest() {
    Camera2D cam = SceneManager.CurrentSceneNode.GetNode<Camera2D>(nameof(Camera2D));
    Vector2 mousePosition = InputKeyBoard.MousePosition;
    List<Hit2D> list = new List<Hit2D>();
    CollisionObject2D[] exclude = new CollisionObject2D[] {
        ignoreCol1,
        ignoreCol2
        ignoreCol3
    }
    if (Physics2D.RayCastHitAll(cam, mousePosition, exclude, 2U, list)) {
        foreach(var hit in list) {
            GD.Print(hit.ID);
            GD.Print(hit.RID);
            GD.Print(hit.Collision);
            GD.Print(hit.MetaData);
            GD.Print(hit.Name);
        }
    }
}
```
## RayCast(Camera2D, Vector2, Vector2, CollisionObject2D[], uint, out Hit2D)
##### Description
Creates a ray that returns a collision.
##### Parameter:Camera2D camera
The camera that is used in the scene.
##### Parameter:Vector2 from
A screen position.
##### Parameter:Vector2 to
The end position of the line
##### Parameter:CollisionObject2D[] exclude
A list of colliders that will be ignored.
##### Parameter:uint collisionLayer
And the target layer of the collider.
##### Parameter:out Hit2D hit
Returns a `Hit2D` object that contains the collision information.
##### Return
Returns a Boolean value indicating whether the collision occurred.
##### Overload
`static bool RayCast(Camera2D, Vector2, Vector2, out Hit2D)`<br>
`static bool RayCast(Camera2D, Vector2, Vector2, uint, out Hit2D)`<br>
`static bool RayCast(Camera2D, Vector2, Vector2, CollisionObject2D[], out Hit2D)`
```c#
public static void MainTest() {
    Camera2D cam = SceneManager.CurrentSceneNode.GetNode<Camera2D>(nameof(Camera2D));
    Vector2 mousePosition = InputKeyBoard.MousePosition;
    CollisionObject2D[] exclude = new CollisionObject2D[] {
        ignoreCol1,
        ignoreCol2
        ignoreCol3
    }
    if (Physics2D.RayCast(cam, mousePosition, Vector2.Up * 25f, exclude, 2U, out Hit2D hit)) {
        GD.Print(hit.ID);
        GD.Print(hit.RID);
        GD.Print(hit.Collision);
        GD.Print(hit.MetaData);
        GD.Print(hit.Name);
    }
}
```