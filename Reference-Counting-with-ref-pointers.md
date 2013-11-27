### Why do we need it?

GLOW objects that represent OpenGL objects, e.g. a `glow::Texture`, cannot be copied (the copy constructors are private). That's because each of those objects represents OpenGL state which is connected to the video memory. On destruction of the GLOW object, the OpenGL resources will be freed. That would mean any copies would contain an invalid OpenGL id, or worse a wrong id, when a new resource was created in the meantime. So we made it illegal to copy those objects. We still want to be able to share those objects, though. That's why GLOW uses pointers most of the time. The problem then is determining who owns the object and who will delete it. The solution in GLOW is reference counting.

### How do I use it?

Each of those objects is derived from `Referenced` and thus have their own reference counter. It can be modified by calling `ref()` and `unref()`, but that is not the preferred way to use it.
Instead GLOW provides the `ref_ptr` template which automatically manages the reference counting for you (similar to OSG's ref_ptr).
When all copies of `ref_ptr` go out of scope, the internal GLOW object will be deleted and the OpenGL resource freed.

Unlike `std::shared_ptr` a `ref_ptr` does not store the reference count inside of the pointer, but on the object itself. This has the advantage that it is not necessary to pass `shared_ptr` copies in all method signatures, but instead simple pointers can be passed and assigned to another `ref_ptr` later without breaking the reference count.

### Uses

Use it for automatic deletion on scope exit.
```
{ // new scope
  glow::ref_ptr<glow::Texture*> texture = new glow::Texture();
} // texture will be deleted at the end of this scope
```

Use it to share GLOW objects between several different objects as members.
```
struct MyObject
{
  glow::ref_ptr<glow::Texture*> texture;
}

...
glow::Texture* texture = new glow::Texture();

MyObject a;
a.texture = texture;

MyObject b;
b.texture = texture;

// texture will be deleted when both a and b are deleted
...
```

Use it like a normal pointer, you can dereference it, use the `->` operator and implicitly cast it to a plain pointer.
```
void my_function(glow::Texture* texture);

// use it like a normal pointer
glow::ref_ptr<glow::Texture*> texture = new glow::Texture();
texture->setParameter(GL_TEXTURE_MIN_FILTER, GL_LINEAR);

// pass it to functions that do not use ref_ptr
my_function(texture);
```