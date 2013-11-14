GLOW uses the OpenGL function pointers provided by GLEW. So before using any GLOW classes, GLEW needs to be properly initialized, or all function pointers will resolve to `nullptr` and most GLOW calls will result in a segmentation fault.
The following code shows how to initialize the GLEW library. Before initializing, the `glewExperimental` flag has to be set in order to enable more recent OpenGL features, which are used by some GLOW classes as well.

Also remember that you need an active OpenGL context before calling any GLEW or GLOW functions. That can be achieved by a number of different libraries. GLOW provides context creation in the GLOWWINDOW module which wraps GLFW.

```
#include <GL/glew.h>

int main()
{
  glewExperimental = GL_TRUE;

  if (glewInit() != GLEW_OK)
  {
    // handle error
    return 1;
  }

  // create a context

  // use GLOW safely ...

  return 0;
}
```