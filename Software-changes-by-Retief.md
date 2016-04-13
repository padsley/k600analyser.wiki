# Stuff taken out of the odb 

Nobody likes the odb.

But it played a role in being the edit-able repository for parameters that are used in the analysis. 
These parameters are not hardcoded as they change from experiment to experiment, and you dont want 
everybody messing around inside the code.

However, since Phil's work on adding analysis software for ancillary detectors, he added the config file to,
amongst other things, keep track of the channel and module numbers of the ADCs and TDCs connected to DSSSD's etc.
We started to migrate a lot of the other experimental parameters that used to be in the ODB to this config file,
as it is a lot more user-friendly.

This migration is not complete, so apologies for the problems you are still to experience.

Also note, the ODB is part of MIDAS, which we are stuck with, and there are a lot of other things happening 
inside the ODB. So it is not so easy to just simply get rid of it.

The idea is to have nothing in the ODB that is experiment/analysis dependent. That way we can always use just
one ODB file and no longer suffer from the pesky commands such as this one whenever you forget to add or
delete a parameter from the odb:
[Analyzer,ERROR] [odb.c:9054:db_open_record,ERROR] struct size mismatch for "/Analyzer/Parameters/main" (expected size: 56, size in ODB: 192)

Currently the only things in the ODB are:
in Analyzer/Parameters/focalplane/

x1_driftt_low                   6100
x1_driftt_hi                    8050
x2_driftt_low                   6100
u1_driftt_low                   6100
u2_driftt_low                   6100
x2_driftt_hi                    8050
u2_driftt_hi                    8050
u1_driftt_hi                    8050
lowtof                          4800
hitof                           4870
lowpad1                         1
lowpad2                         0
hipad1                          2500
hipad2                          4096

in Analyzer/Parameters/GLOBAL/
misswires                       2
max_tdc_channels                1000
min_x_wires                     3
min_u_wires                     3
max_x_wires                     9
max_u_wires                     8
lut_x1_offset                   30
lut_u1_offset                   30
lut_x2_offset                   30
lut_u2_offset                   30
x1_1st_wire_chan                0
x1_last_wire_chan               200
x2_1st_wire_chan                500
x2_last_wire_chan               700
u1_1st_wire_chan                300
u1_last_wire_chan               443
u2_1st_wire_chan                800
u2_last_wire_chan               943

These are rarely changed, so they can stay there for now.

The other parameters that used to go into the ODB are now mostly in the config file.
These include the lineshape correction factors, the VDC separation parameters.
At present the thetaFP to thetaSCAT parameters are hardcoded in FocalPlane.c, which is to change soon...


## How to get rid of the adc and qdc directories in the ODB:/Analyzer/Parameters/
In /Analyzer/Parameters/ there are directories for the ADC and QDC for gain parameters.
These are needed because of this section in the code for the ADC (it looks the same in the QDC)

-- For ODB: from /Analyzer/Parameters/----------------------------

**ADC_PARAM adc_param;**

-- Module declaration --------------------------------------------

INT adc_event(EVENT_HEADER *, void *);

INT adc_init(void);

INT adc_bor(INT run_number);

INT adc_eor(INT run_number);

**ADC_PARAM_STR(adc_param_str);**

ANA_MODULE adc_module = {

   "ADC",                       /* module name           */

   "Retief Neveling",           /* author                */

   adc_event,                   /* event routine         */

   adc_bor,                     /* BOR routine           */

   adc_eor,                     /* EOR routine           */

   adc_init,                    /* init routine          */

   NULL,                        /* exit routine          */

**   &adc_param,                  /* parameter structure   */ **

**   sizeof(adc_param),           /* structure size        */ **

**   adc_param_str,               /* initial parameters    */ **

};

As we dont need the adc parameters in the analysis (it took the form in the odb of an array of 16 channels 
called "software gain"), we can just comment out the above lines that are boldface 
(something wrong with this editor: the last three lines should also be boldface)

Also do the same for the QDC.




# Stuff still to change
I see in the routine CalcThetaScat in FocalPlane.C that the parameters to get from ThFP to ThSCAT
are hardcoded:
  double *ThetaSCATPars = new double[6];
  ThetaSCATPars[0] = -1.05242;  
  ThetaSCATPars[1] =  0.00022768; 
  ThetaSCATPars[2] =  0;   
  ThetaSCATPars[3] =  35.0792;   
  ThetaSCATPars[4] = -0.0119133; 
  ThetaSCATPars[5] =  0;  

This is not ideal and these parameters should make their way to the config file.

