import 'package:flame/components.dart';
import 'package:flame/game.dart';
import 'dart:ui';
import '../my_game.dart';
import 'paddle.dart';

class Ball extends CircleComponent {
  late Vector2 velocity;
  final MyGame gameReference;
  static const double speed = 300;
  static const double radius = 10;

  Ball({
    required Vector2 position,
    required this.gameReference,
  }) : super(
    position: position,
    radius: radius,
    paint: Paint()..color = const Color.fromARGB(255, 100, 200, 255),
  );

  @override
  Future<void> onLoad() async {
    velocity = Vector2(150, -150);
  }

  @override
  void update(double dt) {
    super.update(dt);

    // Update position
    position += velocity * dt;

    // Wall collision (left and right)
    if (position.x - radius <= 0 || position.x + radius >= gameReference.size.x) {
      velocity.x *= -1;
      position.x = position.x - radius <= 0 ? radius : gameReference.size.x - radius;
    }

    // Top and bottom wall collision
    if (position.y - radius <= 0) {
      velocity.y *= -1;
      position.y = radius;
    }

    // Paddle collision detection
    checkPaddleCollision(gameReference.playerPaddle);
    checkPaddleCollision(gameReference.aiPaddle);
  }

  void checkPaddleCollision(Paddle paddle) {
    final ballLeft = position.x - radius;
    final ballRight = position.x + radius;
    final ballTop = position.y - radius;
    final ballBottom = position.y + radius;

    final paddleLeft = paddle.position.x;
    final paddleRight = paddle.position.x + paddle.width;
    final paddleTop = paddle.position.y;
    final paddleBottom = paddle.position.y + paddle.height;

    // Check if ball is within paddle bounds
    if (ballLeft < paddleRight &&
        ballRight > paddleLeft &&
        ballTop < paddleBottom &&
        ballBottom > paddleTop) {
      
      // Determine collision side and bounce
      final paddleCenterX = paddle.position.x + paddle.width / 2;
      final relativeIntersectX = position.x - paddleCenterX;
      final normalizedRelativeIntersectX = relativeIntersectX / (paddle.width / 2);

      // Bounce ball away from paddle
      velocity.y *= -1.05; // Slight speed increase
      velocity.x = normalizedRelativeIntersectX * speed;

      // Move ball out of paddle to prevent multiple collisions
      position.y = paddle.position.y - radius - 5;
      if (paddle == gameReference.playerPaddle) {
        position.y = paddle.position.y - radius;
      } else {
        position.y = paddle.position.y + paddle.height + radius;
      }
    }
  }
}
