Funkcija ima dva parametra. Prvi je sam kod u vidu binarnog osmobitnog broja u kome setovani bit uključuje dati LED kanal. Duration je vrednost koja ukazuje koliko taktova će funkcija „zakočiti“ izvršavanje programa, kako bi se u nekim aplikacijama podesilo trajanje sijanja LED izlaza.

Signali setLED(buffer, duration):
![setLED(buffer, duration)](https://www.magazinmehatronika.com/wp-content/uploads/2020/04/setLED.png)



```C
void setLED (unsigned int buffer, unsigned long duration)   // SetLED (LED output, duration) function
{
unsigned int i;
        i=8;
        while(i--)
        {
             if ((buffer & (0x01<<(i))) != 0 )
             {
                 P1OUT |= BIT7;
             }
             else
             {
                 P1OUT &= ~BIT7;
             }
             __delay_cycles(30);
             P1OUT ^= BIT5;                                   // CLK
             __delay_cycles(30);
             P1OUT ^= BIT5;
             __delay_cycles(30);
        }
        P1OUT ^= BIT1;                                       // LE active
        __delay_cycles(30);
        P1OUT ^= BIT1;
        __delay_cycles(30);
        P1OUT ^= BIT0;                                      // OE active
        while ((duration--)>0)
        __delay_cycles(1);
}