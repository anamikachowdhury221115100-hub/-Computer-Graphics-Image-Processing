# -Computer-Graphics-Image-Processing
#include <GL/glut.h>
#include <cmath>

// Rotation angles for planets
float angleMercury = 0;
float angleVenus   = 0;
float angleEarth   = 0;
float angleMars    = 0;
float angleJupiter = 0;
float angleSaturn  = 0;
float angleUranus  = 0;
float angleNeptune = 0;

// Draw a filled circle
void drawCircle(float radius)
{
    glBegin(GL_TRIANGLE_FAN);
    glVertex2f(0, 0);
    for (int i = 0; i <= 100; i++)
    {
        float theta = 2.0f * 3.1416f * i / 100;
        glVertex2f(cos(theta) * radius, sin(theta) * radius);
    }
    glEnd();
}

// Draw orbit
void drawOrbit(float radius)
{
    glBegin(GL_LINE_LOOP);
    for (int i = 0; i < 100; i++)
    {
        float theta = 2.0f * 3.1416f * i / 100;
        glVertex2f(cos(theta) * radius, sin(theta) * radius);
    }
    glEnd();
}

// Display function
void display()
{
    glClear(GL_COLOR_BUFFER_BIT);

    // 🌞 Sun
    glColor3f(1.0, 0.7, 0.0);
    drawCircle(0.12);

    // Mercury
    glColor3f(0.5, 0.5, 0.5);
    drawOrbit(0.2);
    glPushMatrix();
    glRotatef(angleMercury, 0, 0, 1);
    glTranslatef(0.2, 0, 0);
    drawCircle(0.02);
    glPopMatrix();

    // Venus
    glColor3f(1.0, 0.6, 0.2);
    drawOrbit(0.28);
    glPushMatrix();
    glRotatef(angleVenus, 0, 0, 1);
    glTranslatef(0.28, 0, 0);
    drawCircle(0.03);
    glPopMatrix();

    // Earth
    glColor3f(0.0, 0.0, 1.0);
    drawOrbit(0.36);
    glPushMatrix();
    glRotatef(angleEarth, 0, 0, 1);
    glTranslatef(0.36, 0, 0);
    drawCircle(0.035);
    glPopMatrix();

    // Mars
    glColor3f(1.0, 0.0, 0.0);
    drawOrbit(0.44);
    glPushMatrix();
    glRotatef(angleMars, 0, 0, 1);
    glTranslatef(0.44, 0, 0);
    drawCircle(0.03);
    glPopMatrix();

    // Jupiter
    glColor3f(0.9, 0.7, 0.5);
    drawOrbit(0.55);
    glPushMatrix();
    glRotatef(angleJupiter, 0, 0, 1);
    glTranslatef(0.55, 0, 0);
    drawCircle(0.06);
    glPopMatrix();

    // Saturn
    glColor3f(0.9, 0.8, 0.6);
    drawOrbit(0.68);
    glPushMatrix();
    glRotatef(angleSaturn, 0, 0, 1);
    glTranslatef(0.68, 0, 0);
    drawCircle(0.05);
    glPopMatrix();

    // Uranus
    glColor3f(0.5, 0.8, 0.9);
    drawOrbit(0.80);
    glPushMatrix();
    glRotatef(angleUranus, 0, 0, 1);
    glTranslatef(0.80, 0, 0);
    drawCircle(0.045);
    glPopMatrix();

    // Neptune
    glColor3f(0.2, 0.3, 1.0);
    drawOrbit(0.92);
    glPushMatrix();
    glRotatef(angleNeptune, 0, 0, 1);
    glTranslatef(0.92, 0, 0);
    drawCircle(0.045);
    glPopMatrix();

    glFlush();
}

// Animation timer
void timer(int)
{
    angleMercury += 4.0;
    angleVenus   += 3.0;
    angleEarth   += 2.0;
    angleMars    += 1.6;
    angleJupiter += 1.0;
    angleSaturn  += 0.8;
    angleUranus  += 0.6;
    angleNeptune += 0.5;

    glutPostRedisplay();
    glutTimerFunc(30, timer, 0);
}

// Initialization
void init()
{
    glClearColor(0, 0, 0, 1);
    glMatrixMode(GL_PROJECTION);
    glLoadIdentity();
    gluOrtho2D(-1, 1, -1, 1);
}

// Main
int main(int argc, char** argv)
{
    glutInit(&argc, argv);
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB);
    glutInitWindowSize(700, 700);
    glutCreateWindow("2D Solar System - All Planets");

    init();
    glutDisplayFunc(display);
    glutTimerFunc(0, timer, 0);

    glutMainLoop();
    return 0;
}
