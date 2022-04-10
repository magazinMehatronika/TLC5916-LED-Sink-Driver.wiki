U ovoj fukciji TLC5916 prelazi u specijalni mod u kome može izvršiti dve komande. Jedna je za podešavanje intenziteta sijanja LED kanala, koja se kodira po originalnom datašitu (http://www.ti.com/lit/gpn/TLC5916) – writeConfigurationCode(code).

Signali setToSpecialMode():
![setToSpecialMode()](https://www.magazinmehatronika.com/wp-content/uploads/2020/04/setToSpecialMode1.png)

Signali writeConfigurationCode(code):
![writeConfigurationCode(code)](https://www.magazinmehatronika.com/wp-content/uploads/2020/04/writeConfigurationCode-1.png)



```C
void writeConfigurationCode (unsigned int code)   // writeConfigurationCode (code=CM|HC|CC0...CC5) function
{

    P1OUT &= ~BIT5;

    unsigned int i;
        i=8;
        P1OUT &= ~BIT1;                                  // LE deactive
        __delay_cycles(30);
        P1OUT |= BIT0;                                     // OE active
        __delay_cycles(30);

        while(i--)
        {
             if ((code & (0x01<<(7-i))) != 0 )
             {
                 P1OUT |= BIT7;
             }
             else
             {
                 P1OUT &= ~BIT7;
             }
             __delay_cycles(30);
             P1OUT ^= BIT5;                                 // CLK
             __delay_cycles(30);
            P1OUT ^= BIT5;
            __delay_cycles(30);
            if (i == 1) {P1OUT |= BIT1; }                // LE active
        }

        P1OUT &= ~BIT1;                                  // LE deactive
        __delay_cycles(30);
}


