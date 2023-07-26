# ⚠ Work In Progress - Come Back Soon! ⚠

# About
* What is my platformer movement for?
* Why should you use it?
* Why shouldn't you use it?
# Getting Started
### Run  
``` javascript
float targetSpeed = _moveInput.x * Data.runMaxSpeed;
float speedDif = targetSpeed - RB.velocity.x;
float movement = speedDif * accelRate;
RB.AddForce(movement * Vector2.right, ForceMode2D.Force);
```
### Jump
### Wall Jump
### Dash
# Manual
