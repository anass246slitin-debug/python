
from machine import Pin, PWM
from time import sleep

# Configuration du servo
servo = PWM(Pin(18), freq=50)

# Fonction pour contrôler l'angle
def angle_servo(angle):
    min_duty = 3277
    max_duty = 6553

    duty = int(min_duty + (angle / 180) * (max_duty - min_duty))

    servo.duty_u16(duty)

# Programme principal
while True:

    for angle in range(0, 181, 10):
        angle_servo(angle)
        sleep(0.1)

    for angle in range(180, -1, -10):
        angle_servo(angle)
        sleep(0.1)
