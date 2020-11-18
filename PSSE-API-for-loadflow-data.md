Welcome to the PowerSystemWiki wiki!
This page aims to show the most frequent and useful API for PSSE loadflow set-up 

## Rpu, Xpu assignment 
ierr = psspy.branch_chng_3(fromBus,toBus,'1',REALAR1=Rpu, REALAR2=Xpu)

## Plant scheduled voltage change
psspy.plant_data_3(99999,0,0,[1.15,0])

## OLTC SET-up
Vmax = 1.045
Vmin = 1.025
CR1=0.0
CX1=0.0
psspy.two_winding_chng_5(102, 1001, r"""1""", REALARI17=Vmax, REALARI18=Vmin, REALARI19=CR1, REALARI20=CX1)
