# Welcome to the HGCROCSketches wiki!

This repository is for exploring and developing scripts for `pflib` library, responsible for communicating with the Polarfire FPGA on the HCAL and ECAL front ends for LDMX. The front ends readout the SiPM signals (which correspond to the light collected in the scintillator bars). Check out the `pflib` library in the formal LDMX codespace [here](https://github.com/LDMX-Software/pflib). 

`pflib`'s primary executable, [`pftool`](https://github.com/LDMX-Software/pflib/tree/main/tool), has an interactive mode. The user would navigate a series of menus to configure the Polarfire FPGA and conduct tests like charge injection. Alternatively, one can run `pftool` in a scripting mode, using argument `-s`. This repository contains these scripts. The scripts are equivalent to lists of menu selections. 

Communication with the FPGA runs through Rogue and uHAL. 

# Testbeam electronics readout overview 
<img width="631" alt="readout workflow" src="https://user-images.githubusercontent.com/24938744/160615905-0c15a4dd-fef7-4148-971b-48fd902c353c.png">

*Image from* [LDMX CERN Test Beam Readout Specification Document](https://docs.google.com/document/d/1IMJUOEzVnT-MHe2fJFSLsqBR9T6FTpqf_GP15dnBRMo/edit?usp=sharing)

## Glossary 
- **HCal** Hadronic calorimeter 
- **TS** Trigger scintillator 
- **RCE** Reconfigurable cluster element 
    - **DPM** Data processing module 
    - **DTM** Timing module 
- **RTM** Rear transmission module 
- **Backplane** 
- **CMB** Counter mother board, which holds the SiPMs. The SiPMs collect light from the scintillator bars. 
![CMB](https://user-images.githubusercontent.com/24938744/160644508-79115cfc-775b-49af-86a8-9e8c7880a7e8.jpeg)

We can use an enclosed CMB inside a dark box to make tests, particularly LED flashes, to make calibrations. 

# Setup (per ssh session)
1. Connect to the CERN network, either by connecting to the wifi network "CERN" on-site or by logging into lxplus. 
2. Connect to the LDMX DAQ computer in the experimental hutch, `ssh ldmx@ldmxdaq-test.cern.ch`. Ask a team member for the password. 
3. Once connected to the LDMX DAQ computer, enter the `pflib` library directory. The [`pflib` library](https://github.com/LDMX-Software/pflib) is responsible for communications with the FPGA within the LDMX HCal and ECal front end chips. 
4. Establish a server-client relationship between the DAQ computer and the FPGA using command `srogue`. [[More information on Rogue]](https://github.com/LDMX-Software/pflib#rogue)
5. Export definitions for connecting to one of the backplates.
    - `0`: `source dpm0_setup.sh`
    - `1`: `source dpm1_setup.sh`, matches the Lund backplate pattern
```
# Assign the library path 
export LD_LIBRARY_PATH=/opt/cactus/lib:${LD_LIBRARY_PATH}

# Set up the IP bus for communications with uHAL
export IPBUS_MAP_PATH=/home/ldmx/pflib/pflib/uhal

# Export the path to the pftool configuration (.pftoolrc file format) 
export PFTOOLRC=/home/ldmx/pflib/pflib/dpm1.pftoolrc
```

# Configuring the FPGA after power-cycling 
`./pflib/pftool cob1-dpm1 -s run/general_setup.txt`

# Data collection 
## Charge injection
The purpose of charge injection is to assess the dynamic range of the SiPMs. 
1. Turn on the charge injection, `./pflib/pftool cob1-dpm1 -s run/charge_injection_setup_on.txt`
2. Run the charge injection, `./pflib/pftool cob1-dpm1 -s run/pulseScan.txt`
**We may have to clear our `data/led` directory before running..**

## LED flash and single-photoelectron spectrum 
The purpose of the LED flash is to measure the single-photoelectron spectrum, from which we can extract the gain for the ADC. 

# Data decoding 
```
./pflib/pfdecoder -r 0 -a ./data/led/0.raw | tee ./data/led/0.txt
./pflib/pfdecoder -r 0 -a ./data/led/1.raw | tee ./data/led/1.txt
./pflib/pfdecoder -r 0 -a ./data/led/2.raw | tee ./data/led/2.txt
./pflib/pfdecoder -r 0 -a ./data/led/3.raw | tee ./data/led/3.txt
./pflib/pfdecoder -r 0 -a ./data/led/4.raw | tee ./data/led/4.txt
./pflib/pfdecoder -r 0 -a ./data/led/5.raw | tee ./data/led/5.txt
./pflib/pfdecoder -r 0 -a ./data/led/6.raw | tee ./data/led/6.txt
./pflib/pfdecoder -r 0 -a ./data/led/7.raw | tee ./data/led/7.txt
./pflib/pfdecoder -r 0 -a ./data/led/8.raw | tee ./data/led/8.txt
./pflib/pfdecoder -r 0 -a ./data/led/9.raw | tee ./data/led/9.txt
./pflib/pfdecoder -r 0 -a ./data/led/10.raw | tee ./data/led/10.txt
./pflib/pfdecoder -r 0 -a ./data/led/11.raw | tee ./data/led/11.txt
./pflib/pfdecoder -r 0 -a ./data/led/12.raw | tee ./data/led/12.txt
./pflib/pfdecoder -r 0 -a ./data/led/13.raw | tee ./data/led/13.txt
./pflib/pfdecoder -r 0 -a ./data/led/14.raw | tee ./data/led/14.txt
ls

scp -r ldmx@ldmxdaq-test.cern.ch:/home/ldmx/pflib/data/led ./chargeScan2
python run.py
```

# Calibrations
## Pedestal alignment 

## Time-over-threshold (TOT) threshold 

## Time-of-arrival (TOA) threshold 