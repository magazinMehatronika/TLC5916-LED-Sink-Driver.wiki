Funkcija za čitanje eventualne greške prilikom rada readErrorStatusCode().

`` C
int readErrorStatusCode (void) {

    unsigned int i=8;
    unsigned int code=0x00;

    P1OUT &= ~BIT5;                          // CLK low
    P1OUT &= ~BIT1;                          // LE deactive
    __delay_cycles(30);
    P1OUT |= BIT0;                              // OE active
    __delay_cycles(30);

    // 1 clk
    P1OUT &= ~BIT0;                          // OE deactive
    __delay_cycles(30);
        P1OUT ^= BIT5;                         // CLK
        __delay_cycles(30);
        P1OUT ^= BIT5;
        __delay_cycles(30);

    // 2 clk
        P1OUT ^= BIT5;                         // CLK
        __delay_cycles(30);
        P1OUT ^= BIT5;
        __delay_cycles(30);

    // 3 clk
            P1OUT ^= BIT5;                      // CLK
            __delay_cycles(30);
            P1OUT ^= BIT5;
            __delay_cycles(30);

     // 2 us from 1clk!!!
      // read Error Status Code
            while(i--)
             {
                P1OUT ^= BIT5;                     // CLK
                __delay_cycles(30);
                P1OUT |= BIT1;                      // LE active
                __delay_cycles(30);

                if ((P2OUT & 0x01) != 0 )
                  {
                      code |= (0x01<<i) ;
                  }
                  else
                  {
                      code &= !(0x01<<i) ;
                  }
                  __delay_cycles(30);
                  P1OUT ^= BIT5;                     // CLK
                  __delay_cycles(30);
             }
    return(code);}