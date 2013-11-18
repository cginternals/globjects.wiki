GLOW uses the OpenGL function pointers provided by GLEW. So before using any GLOW classes, GLEW needs to be properly initialized, or all function pointers will resolve to `nullptr` and most GLOW calls will result in a segmentation fault.
The following code shows how to initialize the GLEW library. Before initializing, the `glewExperimental` flag has to be set in order to enable more recent OpenGL features, which are used by some GLOW classes as well.

Also remember that you need an active OpenGL context before calling any GLEW or GLOW functions. That can be achieved by a number of different libraries. GLOW provides context creation in the GLOWWINDOW module which wraps GLFW. Only call `glewInit` after you already have an active context.

Sometimes `glewInit` can cause a `GL_INVALID_ENUM` error, which is safe to ignore ([http://www.opengl.org/wiki/OpenGL_Loading_Library](http://www.opengl.org/wiki/OpenGL_Loading_Library)). However, that error will remain on OpenGL's error stack and future error check's in GLOW will fail (and throw an exception, depending on how you compiled GLOW). Clearing the error stack before any subsequent GLOW calls avoids that. You can do this by either calling `glow::Error::clear()` once or by manually calling `glGetError()` until the stack is empty.

```
#include <GL/glew.h>

int main()
{
  // create a context

  glewExperimental = GL_TRUE;

  if (glewInit() != GLEW_OK)
  {
    // handle error
    return 1;
  }

  glow::Error::clear(); // ignores GL_INVALID_ENUM sometimes caused by glew

  // use GLOW safely ...

  return 0;
}
```