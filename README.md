# Studying A Tour of C++

## 4.5 Class Hierarchies

<img width="429" height="291" alt="Shape inheritance hierarchy showing Circle, Triangle, and Smiley" src="https://github.com/user-attachments/assets/8563a18c-da72-4bfb-bf9d-0918b9e6d9b9" />

`Circle` and `Triangle` inherit directly from `Shape`. `Smiley` inherits directly from `Circle` and indirectly from `Shape`.

### 1. Define the common interface

`Shape` defines the operations shared by all shapes. It is an abstract class because it declares pure virtual functions.

```cpp
class Shape {
public:
    virtual Point center() const = 0;
    virtual void move(Point to) = 0;
    virtual void draw() const = 0;
    virtual void rotate(int angle) = 0;
    virtual ~Shape() {}
};
```

### 2. Call virtual functions through `Shape*`

`v` is a reference to a vector of `Shape*` pointers. Each iteration copies one pointer into `p`. That pointer refers to the `Shape` base class subobject of the corresponding shape.

```cpp
void rotate_all(std::vector<Shape*>& v, int angle)
{
    for (auto p : v) {
        p->rotate(angle);
    }
}
```

In the usual vtable implementation, the virtual table pointer (`vptr`) is stored at the same offset within each `Shape` base class subobject. A call to `p->rotate(angle)` uses the `vptr` and the virtual function table (`vtbl`) to select the `rotate()` implementation for the object's actual type.

### 3. Define a concrete shape

To define a particular shape, declare that it inherits from `Shape` and specify its data and behavior. `Circle` stores its center and radius and implements the virtual functions declared by `Shape`.

```cpp
class Circle : public Shape {
public:
    Circle(Point p, int rr);

    Point center() const override { return x; }
    void move(Point to) override { x = to; }
    void draw() const override;
    void rotate(int) override {}

private:
    Point x;
    int r;
};
```

Because `Circle` publicly inherits from `Shape`, a `Shape*` can point to the `Shape` base class subobject of a `Circle` object.

### 4. Define `Smiley`

`Smiley` publicly inherits from `Circle` and uses that base class for the outline of the face. It stores pointers to the eye and mouth shapes.

```cpp
class Smiley : public Circle {
public:
    Smiley(Point p, int r) : Circle{p, r}, mouth{nullptr} {}

    ~Smiley() override
    {
        delete mouth;
        for (auto p : eyes) {
            delete p;
        }
    }

    void move(Point to) override;
    void draw() const override;
    void rotate(int) override;

    void add_eye(Shape* s) { eyes.push_back(s); }
    void set_mouth(Shape* s);
    virtual void wink(int i);

private:
    std::vector<Shape*> eyes;
    Shape* mouth;
};
```

`add_eye()` stores the pointer it receives. If the caller supplies a `Circle` as an eye, the stored pointer points to the `Shape` subobject inside that eye's `Circle` object. If `eyes` is passed to `rotate_all()`, the function uses those stored pointers to rotate the eye shapes.

### 5. Draw the face, eyes, and mouth

`Circle::draw()` draws the outline of the current `Smiley` object. Each `p->draw()` draws an eye using that eye object's virtual `draw()` function. The last call draws the mouth.

```cpp
void Smiley::draw() const
{
    Circle::draw();

    for (auto p : eyes) {
        p->draw();
    }

    mouth->draw();
}
```

This implementation assumes that a mouth has been set before `draw()` is called.
