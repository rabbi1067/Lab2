# CSE444 Lab 5 Practice

Index Buffer, 3D Model, Transformation আর Input-এর সম্ভাব্য প্রশ্ন

#### 2D শেপ

#### 3D মডেল

#### Rotation

#### Scale ও Translation

#### মাউস ও অন্যান্য

## C চাপলে cube-এর রঙ উল্টে যাবে, আবার চাপলে আগের রঙ।

### কোথায় বদলাবেন

- ধাপ ২ ও ৩: shader-এর uniform, gl_Position, CompileShaders()
- ধাপ ৪ ও ৫: শুরুর variable আর while loop-এর input
- ধাপ ৬: নতুন matrix

```
// প্রশ্ন: C চাপলে cube-এর রঙ উল্টে যাবে, আবার চাপলে আগের রঙ।
// Base file: 3DCube.cpp
#define _USE_MATH_DEFINES
#include <stdio.h>
#include <cmath>
#include <GL/glew.h>
#include <GLFW/glfw3.h>

const GLint WIDTH = 800, HEIGHT = 600;
GLuint VAO, VBO[2], EBO, shader;
GLuint u_rotationX;   // rotXMatrix-এর location
GLuint u_rotationY;   // rotYMatrix-এর location

// ===== ধাপ ১: Shape-এর data =====
GLfloat vertices[] = {   // প্রতি লাইনে একটি বিন্দু x, y, z
    -0.3f, -0.3f, 0.3f,
    0.3f, -0.3f, 0.3f,
    0.3f, 0.3f, 0.3f,
    -0.3f, 0.3f, 0.3f,
    -0.3f, -0.3f, -0.3f,
    -0.3f, 0.3f, -0.3f,
    0.3f, 0.3f, -0.3f,
    0.3f, -0.3f, -0.3f,
    -0.3f, 0.3f, -0.3f,
    -0.3f, 0.3f, 0.3f,
    0.3f, 0.3f, 0.3f,
    0.3f, 0.3f, -0.3f,
    -0.3f, -0.3f, -0.3f,
    0.3f, -0.3f, -0.3f,
    0.3f, -0.3f, 0.3f,
    -0.3f, -0.3f, 0.3f,
    0.3f, -0.3f, -0.3f,
    0.3f, 0.3f, -0.3f,
    0.3f, 0.3f, 0.3f,
    0.3f, -0.3f, 0.3f,
    -0.3f, -0.3f, -0.3f,
    -0.3f, -0.3f, 0.3f,
    -0.3f, 0.3f, 0.3f,
    -0.3f, 0.3f, -0.3f,
};
GLfloat colors[] = {     // প্রতি বিন্দুর R, G, B
    1.0f, 0.0f, 0.0f,
    1.0f, 0.0f, 0.0f,
    1.0f, 0.0f, 0.0f,
    1.0f, 0.0f, 0.0f,
    0.0f, 1.0f, 0.0f,
    0.0f, 1.0f, 0.0f,
    0.0f, 1.0f, 0.0f,
    0.0f, 1.0f, 0.0f,
    0.0f, 0.0f, 1.0f,
    0.0f, 0.0f, 1.0f,
    0.0f, 0.0f, 1.0f,
    0.0f, 0.0f, 1.0f,
    1.0f, 1.0f, 0.0f,
    1.0f, 1.0f, 0.0f,
    1.0f, 1.0f, 0.0f,
    1.0f, 1.0f, 0.0f,
    0.0f, 1.0f, 1.0f,
    0.0f, 1.0f, 1.0f,
    0.0f, 1.0f, 1.0f,
    0.0f, 1.0f, 1.0f,
    1.0f, 0.0f, 1.0f,
    1.0f, 0.0f, 1.0f,
    1.0f, 0.0f, 1.0f,
    1.0f, 0.0f, 1.0f,
};
GLuint indices[] = {     // প্রতি ৩টি সংখ্যা = একটি triangle
    0, 1, 2,
    0, 2, 3,
    4, 5, 6,
    4, 6, 7,
    8, 9, 10,
    8, 10, 11,
    12, 13, 14,
    12, 14, 15,
    16, 17, 18,
    16, 18, 19,
    20, 21, 22,
    20, 22, 23,
};

// ===== ধাপ ২: Shader =====
static const char* vShader = R"(
#version 330
layout (location = 0) in vec3 pos;
layout (location = 1) in vec3 vertexColor;
uniform mat4 rotXMatrix;
uniform mat4 rotYMatrix;
uniform int inv;
out vec3 fragColor;
void main() {
    fragColor = inv == 1 ? vec3(1.0) - vertexColor : vertexColor;
    gl_Position = rotXMatrix * rotYMatrix * vec4(pos, 1.0);
}
)";

static const char* fShader = R"(
#version 330
in vec3 fragColor;
out vec4 color;
void main() { color = vec4(fragColor, 1.0); }
)";

// ===== ধাপ ৩: Buffer তৈরি =====
void CreateObject() {
    glGenVertexArrays(1, &VAO);
    glBindVertexArray(VAO);
    glGenBuffers(2, VBO);

    glBindBuffer(GL_ARRAY_BUFFER, VBO[0]);   // position
    glBufferData(GL_ARRAY_BUFFER, sizeof(vertices), vertices, GL_STATIC_DRAW);
    glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 0, (GLvoid*)0);
    glEnableVertexAttribArray(0);

    glBindBuffer(GL_ARRAY_BUFFER, VBO[1]);   // color
    glBufferData(GL_ARRAY_BUFFER, sizeof(colors), colors, GL_STATIC_DRAW);
    glVertexAttribPointer(1, 3, GL_FLOAT, GL_FALSE, 0, (GLvoid*)0);
    glEnableVertexAttribArray(1);

    glGenBuffers(1, &EBO);                   // index buffer
    glBindBuffer(GL_ELEMENT_ARRAY_BUFFER, EBO);
    glBufferData(GL_ELEMENT_ARRAY_BUFFER, sizeof(indices), indices, GL_STATIC_DRAW);
    glBindVertexArray(0);
}

void AddShader(GLuint program, const char* code, GLenum type) {
    GLuint s = glCreateShader(type);
    glShaderSource(s, 1, &code, NULL);
    glCompileShader(s);
    glAttachShader(program, s);
    glDeleteShader(s);
}

void CompileShaders() {
    shader = glCreateProgram();
    AddShader(shader, vShader, GL_VERTEX_SHADER);
    AddShader(shader, fShader, GL_FRAGMENT_SHADER);
    glLinkProgram(shader);
    u_rotationX = glGetUniformLocation(shader, "rotXMatrix");
    u_rotationY = glGetUniformLocation(shader, "rotYMatrix");
}

int main() {
    if (!glfwInit()) return -1;
    glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 3);
    glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 3);
    glfwWindowHint(GLFW_OPENGL_PROFILE, GLFW_OPENGL_CORE_PROFILE);
    GLFWwindow* window = glfwCreateWindow(WIDTH, HEIGHT, "Lab 5", NULL, NULL);
    if (!window) { glfwTerminate(); return -1; }
    glfwMakeContextCurrent(window);
    glewExperimental = GL_TRUE;
    if (glewInit() != GLEW_OK) { glfwTerminate(); return -1; }
    glViewport(0, 0, WIDTH, HEIGHT);
    CreateObject();
    CompileShaders();

    // ===== ধাপ ৪: শুরুর মান =====
    float thetaX = -45;
    float thetaY = 45;
    int inv = 0;
    bool wasC = false;

    while (!glfwWindowShouldClose(window)) {
        glfwPollEvents();
        glEnable(GL_DEPTH_TEST);
        glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
        glUseProgram(shader);

        // ===== ধাপ ৫: Input (while loop-এর ভেতরে) =====
        bool cNow = glfwGetKey(window, GLFW_KEY_C) == GLFW_PRESS;
        if (cNow && !wasC) inv = 1 - inv;
        wasC = cNow;
        glUniform1i(glGetUniformLocation(shader, "inv"), inv);

        // ===== ধাপ ৬: Matrix বানিয়ে shader-এ পাঠানো =====
        {
            float c = cos(thetaX * M_PI / 180.0f), n = sin(thetaX * M_PI / 180.0f);
            float rotationX[16] = { 1,0,0,0,  0,c,n,0,  0,-n,c,0,  0,0,0,1 };
            glUniformMatrix4fv(u_rotationX, 1, GL_FALSE, rotationX);
        }
        {
            float c = cos(thetaY * M_PI / 180.0f), n = sin(thetaY * M_PI / 180.0f);
            float rotationY[16] = { c,0,-n,0,  0,1,0,0,  n,0,c,0,  0,0,0,1 };
            glUniformMatrix4fv(u_rotationY, 1, GL_FALSE, rotationY);
        }

        glBindVertexArray(VAO);
        glDrawElements(GL_TRIANGLES, 36, GL_UNSIGNED_INT, 0);   // সংখ্যা = index কয়টি
        glBindVertexArray(0);
        glfwSwapBuffers(window);
    }
    glfwDestroyWindow(window);
    glfwTerminate();
    return 0;
}
```