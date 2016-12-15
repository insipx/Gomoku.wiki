# Creating New Clients

The communication protocol that the game uses has been dubbed the Gomoku Inter-Process Shuttle (GIPS) protocol. The GIPS protocol packet itself is defined as:
```
typedef stuct {
  BYTE pid;
  BYTE isWin;
  BYTE move_a;
  BYTE move_b;
  BYTE isEarlyExit;
} gips;
```
and should be packed from any client as a C-type struct of 5 bytes. Each BYTE-type object is represented internally as a single standard C *char* type and should be treated as such for normal operations. 
