
import RPi.GPIO as GPIO
import time

# Set GPIO mode
GPIO.setmode(GPIO.BCM)

# Set GPIO pin
LED = 17

# Configure LED pin as output
GPIO.setup(LED, GPIO.OUT)

try:
    while True:
        GPIO.output(LED, GPIO.HIGH)
        print("LED ON")
        time.sleep(2)

        GPIO.output(LED, GPIO.LOW)
        print("LED OFF")
        time.sleep(2)

except KeyboardInterrupt:
    print("Program stopped")

finally:
    GPIO.cleanup()



Dim num1 As Double
Dim num2 As Double
Dim result As Double
Dim operation As String

Dim firstInput As String = InputBox("Enter First Number", "Calculator")

Dim secondInput As String = InputBox("Enter Second Number", "Calculator")

If Not Double.TryParse(firstInput, num1) Then
    MessageBox.Show("Invalid First Number")
    Return
End If

If Not Double.TryParse(secondInput, num2) Then
    MessageBox.Show("Invalid Second Number")
    Return
End If

operation = InputBox("Choose Operation: +, -, *, /", "Calculator")

Select Case operation

    Case "+"
        result = num1 + num2

    Case "-"
        result = num1 - num2

    Case "*"
        result = num1 * num2

    Case "/"
        If num2 = 0 Then
            MessageBox.Show("Cannot divide by zero!")
            Return
        End If
        result = num1 / num2

    Case Else
        MessageBox.Show("Invalid Operation!")
        Return

End Select

MessageBox.Show(
    "First Number: " & num1.ToString() & vbCrLf &
    "Second Number: " & num2.ToString() & vbCrLf &
    "Operation: " & operation & vbCrLf &
    "Result: " & result.ToString(),
    "Calculator Result"
)
