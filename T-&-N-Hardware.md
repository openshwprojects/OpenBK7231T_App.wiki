<details>
  <summary>Serial Interrupts</summary>

# Some notes on serial interrupts on Beken 7231 T & N

The hardware TX fifo on these devices is 256 bytes deep, so writing bytes from firmware is cheap until the fifo is full.

From user code, you can use 

`uart_is_tx_fifo_full(UART_PORT)`

to detect when the fifo is full.

There are also two TX interrupts which could be useful if implementing a low level protocol.  The SDK has no examples of using these, but the below code snippets illustrate the use of one:

## initialisation

To run interrupts on the uart, you must initialise.  Beken have provided most of the required in the form of one of their device drivers.

Their driver creates a pair of software fifos (kfifo_) of 64 bytes for tx and 64 bytes for rx.

NOTE: for MOST applications you will NOT need to use interrupt controlled TX, because of the large h/w TX fifo.

## TX

The below code uses the TX_FIFO_NEEDWR_CALLBACK to trigger filling of the HW fifo from the s/w fifo.

NOTE: for MOST applications you will NOT need to use interrupt controlled TX, because of the large h/w TX fifo which can be filled from user code...

## RX

(untested by me)

Once initialised, the driver will be filling the s/w RX kfifo with data.

rx s/w fifo occupancy can be found using `kfifo_data_size(uart[UART_PORT_INDEX].rx))`

The kfifo can be peeked as well.

The driver can be used for these functions:

```
// get the rx available bytes in s/w fifo
uint32_t thing;
int len = ddev_control(uart_hdl, CMD_RX_COUNT, (void *)&thing);

// peek bytes iin the rx s/w fifo
uint8_t buff[16];
UART_PEEK_RX peek;
peek.sig = URX_PEEK_SIG;
peek.ptr = buff;
peek.len = 16;
uint32_t len = ddev_control(uart_hdl, CMD_RX_PEEK, (void *)&peek);

// read
uint32_t len = ddev_read(uart_hdl, char *user_buf, UINT32 count, UINT32 op_flag)
```


Code:
```
// this header gets us both uart_pub.h, AND the low level uart.h
#include "command_line.h"

extern UART_S uart[2];


#define UART_PORT UART2_PORT 
#define UART_DEV_NAME UART2_DEV_NAME
#define UART_PORT_INDEX 1 

// call whenever we add some data to the TX kfifo (s/w fifo) to start TX
// if not already running
void startISRTx(int index){
    // only if it is fifo empty, 
    // else interrupt will trigger.
    if (index == 0){
        if (UART1_TX_WRITE_READY){
            uart_set_tx_fifo_needwr_int(UART1_PORT, 1);
        }
    } else {
        if (UART2_TX_WRITE_READY){
            uart_set_tx_fifo_needwr_int(UART2_PORT, 1);
        }
    }
}

// read how much we can send
int getISRFifoSpace(){
    return kfifo_unused(uart[UART_PORT_INDEX].tx);
}

// send up to amount returned by getISRFifoSpace()
// and then trigger TX if needed.
void writeISRFifo(char *src, int count){
    kfifo_put(uart[UART_PORT_INDEX].tx, (UINT8 *)src, count);
    startISRTx(UART_PORT_INDEX);
}


// CALLED FROM ISR!!!
void interruptTxCallback(int uport, void *param){
    uint32_t p = (uint32_t)param;

    switch(p){
        case 0: //CMD_UART_SET_TX_CALLBACK
            // I don't think we need this.  this is TX complete? i.e. fifo empty.
            // this may be good for tight timeout protocols.
            break;
        case 1: {//CMD_UART_SET_TX_FIFO_NEEDWR_CALLBACK
            // assume this is when hardware fifo is past low water mark?.
            // so feed it more from kfifo...
            // note: the kfifo was created by the driver init.
            struct kfifo *fifo = uart[UART_PORT_INDEX].tx;
            tx_interrupt_count++;

            // while we can add data to the fifo...
            while (UART2_TX_WRITE_READY){
                // if any bytes
                if (fifo->out - fifo->in){
                    // read one
                    uint8_t c = *(fifo->buffer + (fifo->out & (fifo->size - 1)));
                    fifo->out++;
                    // write to uart fifo
                    UART_WRITE_BYTE(UART_PORT_INDEX,c);              
                    tx_interrupt_charcount++;
                } else {
                    // disable interrupt, as no more data
                    uart_set_tx_fifo_needwr_int(UART_PORT, 0);
                    break;
                }
            }
        } break;
        
    }
}


static DD_HANDLE uart_hdl;
void interruptinit(){
#ifdef PLATFORM_BEKEN
    UINT32 status;
    UINT32 ret;

    uart_config_t config;
    config.baud_rate = 115200;
    config.data_width = DATA_WIDTH_8BIT;
    config.parity = BK_PARITY_NO;
    config.stop_bits = BK_STOP_BITS_1;
    config.flow_control = FLOW_CTRL_DISABLED;
    config.flags = 0;

    uart_hdl = ddev_open(UART_DEV_NAME, &status, 0);
    ret = ddev_control(uart_hdl, CMD_UART_INIT, (void *)&config);

    struct uart_callback_des cb;
    cb.callback = interruptTxCallback;
    cb.param = (void *)0;
    ret = ddev_control(uart_hdl, CMD_UART_SET_TX_CALLBACK, (void *)&cb);

    cb.param = (void *)1;
    ret = ddev_control(uart_hdl, CMD_UART_SET_TX_FIFO_NEEDWR_CALLBACK, (void *)&cb);

    // enable write interrupt.  Note: this will immediately fire the interrupt;
    // so instead of doing it here, we do it when bytes we have bytes to send
    uint8_t set = 1;
    // we have no documentation about this interrupt - likely it fires when the H/W fifo reaches a low water mark.
    //ret = ddev_control(uart_hdl, CMD_SET_TX_FIFO_NEEDWR_INT, (void *)&set);

    interrupt_initialised = 1;
    //use_interrupts = 1;
#endif
}

```

</details>