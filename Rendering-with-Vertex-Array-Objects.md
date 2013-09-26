The new way to render primitives in OpenGL is using Vertex Array Objects.

Here is typical OpenGL code to create a simple program with simple shaders to build a screen aligned quad and render it.

```
glCreateProgram();
```

And now the GLOW variant of the above code.

```
glow::VertexArrayObject* vao = new glow::VertexArrayObject();
glow::Buffer* cornerBuffer = new glow::Buffer(GL_ARRAY_BUFFER);
glow::Program* program = new glow::Program();

program->attach(
    glow::Shader::fromSource(GL_VERTEX_SHADER, "..."),
    glow::Shader::fromSource(GL_FRAGMENT_SHADER, "...")
);

cornerBuffer->setData(glow::Array<glm::vec2>()
    << glm::vec2(0, 0)
    << glm::vec2(1, 0)
    << glm::vec2(0, 1)
    << glm::vec2(1, 1)
);

vao->binding(0)->setAttribute(program->getAttributeLocation("corner"));
vao->binding(0)->setBuffer(cornerBuffer, 0, sizeof(glm::vec2));
vao->binding(0)->setFormat(2, GL_FLOAT);
vao->enable(program->getAttributeLocation("corner"));

program->use();
vao->drawArrays(GL_TRIANGLE_STRIP, 0, 4);
```