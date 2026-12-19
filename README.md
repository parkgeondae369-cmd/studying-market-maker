# Studying---A-tour-of-C-
[4.5 class hierarchies]


![C++ class hierarchies walkthrough](./cpp-class-hierarchies-slow.gif)


<img width="429" height="291" alt="image" src="https://github.com/user-attachments/assets/8563a18c-da72-4bfb-bf9d-0918b9e6d9b9" />

class Circle is derived from class Shape

1. we must first specify a class that defines the general properties of all shapes
   - General properties are shared by all classes in the inheritance hierarchy.

```cpp
class Shape {    // abstract class
public:
  vir tual Point center() const =0;
  vir tual void move(Point to) =0;
  vir tual void draw() const = 0;
  vir tual void rotate(int angle) = 0;
  vir tual ˜Shape() {} // destr uctor
  // ...
};
```

2. Naturally, this interface is an abstract class: as far as representation is concerned, nothing (except
   the location of the pointer to the vtbl) is common for every Shape.
   - The pointer to the virtual function table (vptr) is stored at the same offset within the Shape base-class part of each derived object.

```cpp
void rotate_all(vector<Shape∗>& v, int angle)    //
{
  for (auto p : v)
    p−>rotate(angle);
}
// v : A reference to a vector of Shape* pointers.
// p ㅡ> Shape subobject :the Shape base class subobject of a derived-class object
// The Shape base class subobject contains a pointer (vptr) to the virtual function table (vtbl)
// by vptr, Calls the derived class’s implementation of the virtual function.
```

3.(Step 2 assumes) To define a particular shapeStep we must say that it is a Shape and specify its particular properties

```cpp
class Circle : public Shape {             //Circle inherits from Shape.  : A Shape* can point to a Circle object.
public:
  Circle(Point p, int rr);
  Point center() const { return x; }
  void move(Point to) { x=to; }
  void draw() const;
  void rotate(int) {}
private:
  Point x;
  int r;
};
```

4.  Smiley publicly inherits from Circle

```cpp
class Smiley : public Circle {
public:
  Smiley(Point p, int r) : Circle{p,r}, mouth{nullptr} { }
  ˜Smiley()
  {
    delete mouth;
    for (auto p : eyes)
      delete p;
  }
  void move(Point to);
  void draw() const;
  void rotate(int);
  void add_eye(Shape∗ s) { eyes.push_back(s); }
  // If you pass a pointer to a Circle to add_eye() and then pass eyes to rotate_all(), p points to the Shape base class subobject inside that Circle object.
  void set_mouth(Shape∗ s);
  vir tual void wink(int i);
  // ...
private:
  vector<Shape∗> eyes;
  Shape∗ mouth;
};
```
5. object creation > draw > delete 

```cpp   
enum class Kind { circle, triangle , smiley };
Shape∗ read_shape(istream& is)
{

switch (k) {
case Kind::circle:
return new Circle{p,r};
case Kind::triangle:
return new Triangle{p1,p2,p3};
case Kind::smiley:
Smiley∗ ps = new Smiley{p,r};
ps−>add_eye(e1);
ps−>add_eye(e2);
ps−>set_mouth(m);
return ps;
}
}

void user()
{
std::vector<Shape∗> v;
while (cin)
v.push_back(read_shape(cin));       //object creation by read_shape > store a pointer in a vector.
draw_all(v);       //call draw
rotate_all(v,45);
for (auto p : v)
delete p;                        //delete
}


void Smiley::draw()     
{
  Circle::draw();
  for (auto p : eyes)
    p−>draw();
  mouth−>draw();
}
```



