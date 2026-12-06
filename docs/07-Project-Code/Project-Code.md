#include "mcc_generated_files/system/system.h"
#include <stdint.h>
#include <stdbool.h>
#include <stddef.h>

/* ==========================================
 * CONFIGURATION CONSTANTS
 * ========================================== */
#define SENSOR_ADC_CHANNEL       ADC_CHANNEL_ANA0
#define DISTANCE_MIN_THRESHOLD   1U
#define DISTANCE_MAX_THRESHOLD   80U
#define DEBUG_BUTTON_ACTIVE_LOW  1U

/* 5-second cooldown for sensor triggers (100 loops x 50 ms = 5000 ms) */
#define SENSOR_COOLDOWN_TICKS    100U

/* ==========================================
 * FUNCTION DECLARATIONS
 * ========================================== */
static uint16_t ReadSensor(void);
static bool DebugButtonPressed(void);
static void SendSerialMessage(const char *message);
static void BuzzerStart(void);
static void BuzzerStop(void);
static void SoundBuzzer(void);
static void SetYesOutputs(void);
static void SetNoOutputs(void);

/* ==========================================
 * SENSOR & BUTTON INPUTS
 * ========================================== */
static uint16_t ReadSensor(void)
{
    return (uint16_t)ADC_ChannelSelectAndConvert(SENSOR_ADC_CHANNEL);
}

static bool DebugButtonPressed(void)
{
#if (DEBUG_BUTTON_ACTIVE_LOW == 1U)
    return (PORTDbits.RD1 == 0U);
#else
    return (PORTDbits.RD1 == 1U);
#endif
}

/* ==========================================
 * UART1 SERIAL OUTPUT
 * ========================================== */
static void SendSerialMessage(const char *message)
{
    if (message != NULL)
    {
        while (*message != '\0')
        {
            while (!UART1_IsTxReady())
            {
                ;
            }
            UART1_Write((uint8_t)*message);
            message++;
        }
    }
}

/* ==========================================
 * BUZZER CONTROL (MCC MELODY PWM2_16BIT)
 * ========================================== */
static void BuzzerStart(void)
{
    uint16_t period = (uint16_t)(((uint16_t)PWM2PRH << 8U) | (uint16_t)PWM2PRL);
    uint16_t halfPeriod = (uint16_t)(period / 2U);

    PWM2_16BIT_SetSlice1Output1DutyCycleRegister(halfPeriod);
    PWM2_16BIT_LoadBufferRegisters();
}

static void BuzzerStop(void)
{
    PWM2_16BIT_SetSlice1Output1DutyCycleRegister(0U);
    PWM2_16BIT_LoadBufferRegisters();
}

static void SoundBuzzer(void)
{
    BuzzerStart();
    __delay_ms(500);
    BuzzerStop();
}

/* ==========================================
 * YES / NO OUTPUT STATES
 * ========================================== */
static void SetYesOutputs(void)
{
    LATDbits.LATD2 = 1U;
    LATDbits.LATD0 = 1U;
    SendSerialMessage("YES\r\n");
    SoundBuzzer();
}

static void SetNoOutputs(void)
{
    LATDbits.LATD2 = 0U;
    LATDbits.LATD0 = 0U;
    BuzzerStop();
    SendSerialMessage("NO\r\n");
}

/* ==========================================
 * MAIN APPLICATION LOOP
 * ========================================== */
int main(void)
{
    SYSTEM_Initialize();

    /* Configure RA0 / ANA0 as Analog Input */
    TRISAbits.TRISA0 = 1U;
    ANSELAbits.ANSELA0 = 1U;

    /* Configure RD1 as Digital Input with Weak Pull-Up */
    TRISDbits.TRISD1 = 1U;
    ANSELDbits.ANSELD1 = 0U;
    WPUDbits.WPUD1 = 1U;

    /* Configure RD0 (LED) and RD2 (Ribbon Output) as Digital Outputs starting LOW */
    TRISDbits.TRISD0 = 0U;
    ANSELDbits.ANSELD0 = 0U;
    LATDbits.LATD0 = 0U;

    TRISDbits.TRISD2 = 0U;
    ANSELDbits.ANSELD2 = 0U;
    LATDbits.LATD2 = 0U;

    BuzzerStop();

    bool previousState = false;
    uint16_t sensorCooldown = 0U;

    for (;;)
    {
        uint16_t sensorValue = ReadSensor();
        bool yesDetected = false;
        bool sensorTriggered = false;

        if (sensorCooldown > 0U)
        {
            sensorCooldown--;
        }

        if ((sensorValue > DISTANCE_MIN_THRESHOLD) &&
            (sensorValue < DISTANCE_MAX_THRESHOLD) &&
            (sensorCooldown == 0U))
        {
            yesDetected = true;
            sensorTriggered = true;
        }

        if (DebugButtonPressed())
        {
            yesDetected = true;
        }

        if (yesDetected != previousState)
        {
            if (yesDetected)
            {
                if (sensorTriggered)
                {
                    sensorCooldown = SENSOR_COOLDOWN_TICKS;
                }
                SetYesOutputs();
            }
            else
            {
                SetNoOutputs();
            }

            previousState = yesDetected;
        }

        __delay_ms(50);
    }

    return 0;
}
