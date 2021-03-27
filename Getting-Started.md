# How to get started with Muzzle
[Installation Guide coming soon]
## Code
Name the file Applet.c
```c
#include "Muzzle.h"
#define SCREEN_WIDTH 800
#define SCREEN_HEIGHT 450
#define TARGET_FPS 60 // if you don't want to lock the fps just set it to 0

void OnAppletUpdate()
{
   Rectangle square = {SCREEN_WIDTH/2-30, SCREEN_HEIGHT/2, 80, 80};
   while(IsAppletAlive())
   {
       BeginDrawing();
           ClearBackground(LIGHTGRAY);
           DrawRectangle(square.x,square.y,square.width,square.height, GRAY);
       EndDrawing();
   }
}
  
void main(void)
{
   Applet myGame = InitalizeApplet(SCREEN_WIDTH, SCREEN_HEIGHT, TARGET_FPS, "My first Muzzle Project");
   StartApplet(&myGame);

   QuitMuzzle();
}