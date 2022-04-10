Ova funkcija prebacuje TLC5916 u normalni režim rada u kome se pozivanjem funckije setLED(code) kontroliše koji od 8 kanala je upaljen, a koji ugašen.

Signali setToNormalMode():
![setToNormalMode()](https://www.magazinmehatronika.com/wp-content/uploads/2020/04/setToNormalMode.png)


```C++
void SetToNormalMode (void)
{
    P1OUT &= ~BIT5;                                     // CLK to Low
// 1 clk
    P1OUT &= ~BIT1;                                    // LE deactive
    __delay_cycles(30);

    P1OUT |= BIT0;                                      // OE active
    __delay_cycles(30);

    P1OUT ^= BIT5;                                     // CLK
    __delay_cycles(30);
    P1OUT ^= BIT5;
    __delay_cycles(30);

// 2 clk
    P1OUT &= ~BIT0;                                 // OE deactive
    __delay_cycles(30);

    P1OUT ^= BIT5;                                   // CLK
    __delay_cycles(30);
    P1OUT ^= BIT5;
    __delay_cycles(30);

// 3 clk
        P1OUT |= BIT0;                               // OE active
        __delay_cycles(30);

        P1OUT ^= BIT5;                              // CLK
        __delay_cycles(30);
        P1OUT ^= BIT5;
        __delay_cycles(30);

// 4 clk
        P1OUT ^= BIT5;                              // CLK
        __delay_cycles(30);
        P1OUT ^= BIT5;
        __delay_cycles(30);


// 5 clk
       P1OUT ^= BIT5;                                 // CLK
        __delay_cycles(30);
        P1OUT ^= BIT5;
        __delay_cycles(30);}