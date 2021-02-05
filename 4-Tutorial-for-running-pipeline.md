Insert setup text here.
```
import orca.proj.tutorial
from datetime import datetime
```

### Calibration steps
Select date/time range of data to use for calibration:
```
    cal_start_time, cal_end_time = calibration_time_range(pathman.utc_times_txt_path, 
                                                          start_time, end_time)
    pm_cal         = pathman.time_filter(start_time=cal_start_time, end_time=cal_end_time)
    BCALdadafiles  = [dadafile for dadafile in pm_cal.utc_times_mapping.values()]
    BCALdates      = [BCALdate for BCALdate in pm_cal.utc_times_mapping.keys()]
    middleBCALfile = BCALdadafiles[int(len(BCALdadafiles)/2)]
    middleBCALdate = BCALdates[int(len(BCALdates)/2)]
```
Get antenna flags from calibration data and plot snapshot of antenna autocorrelations:
```
    msfileantflags = concat_dada2ms(pm_cal.dadafile_dir, middleBCALfile, 
                        f'{pm_cal.gaintable_dir}/{middleBCALdate.date().isoformat()}')
    antflagfile    = flag_bad_ants(msfileantflags)
    ants           = np.genfromtxt(antflagfile, dtype=int, delimiter=',')
    pdffile        = plot_autos(msfileantflags)
```
Convert from `.dada` to Measurement Set and do initial channel flagging:
```
    phase_center = change_phase_centre.get_phase_center(msfileantflags)
    BCALmsfiles  = group([
                       run_dada2ms.s(pm_cal.get_dada_path(f'{s:02d}', t), 
        f'{pm_cal.gaintable_dir}/{middleBCALdate.date().isoformat()}/msfiles/' \
        f'{s:02d}_{t.isoformat()}.ms') | flag_chans.s(f'{s:02d}', crosshand=True, uvcut_m=30, usedatacol=True)
                       for t in pm_cal.utc_times_mapping.keys() for s in range(2,8)
                   ])()
    BCALmsfiles.get()
```
Some default flags:
```
    blfile1  = '/home/mmanders/imaging_scripts/flagfiles/defaults/expansion2expansion.bl'
    blfile2  = '/home/mmanders/imaging_scripts/flagfiles/defaults/flagsRyan_adjacent.bl'
    blfile3  = '/home/mmanders/imaging_scripts/flagfiles/defaults/withinARXboard.bl'
    blfile4  = '/home/mmanders/imaging_scripts/flagfiles/defaults/badbaselines.bl'
    ledafile = '/home/mmanders/imaging_scripts/flagfiles/defaults/leda.ants'
    ledaants = np.genfromtxt(ledafile, dtype=int, delimiter=',')
```
Apply antenna and baseline flags, automated baseline flagging, calibrate (bandpass, phase, leakage):
```
    result   = group([run_integrate_with_concat.s([
        f'{pm_cal.gaintable_dir}/{middleBCALdate.date().isoformat()}/msfiles/' \
        f'{s:02d}_{t.isoformat()}.ms' for t in pm_cal.utc_times_mapping.keys()], 
            pm_cal.get_gaintable_path(middleBCALdate.date(), f'{s:02d}', 'ms'),
            phase_center=phase_center) |
        apply_ant_flag.s(ants.tolist()) | apply_ant_flag.s(ledaants.tolist()) |
        apply_bl_flag.s(blfile1) | apply_bl_flag.s(blfile2) | apply_bl_flag.s(blfile3) | apply_bl_flag.s(blfile4) |
        do_calibration.s() | flag_ants.s() | flag_ants.s(tavg = True)
        for s in range(2,8)
    ])()
``` 
**To run with the pipeline:**
```
CALdate = orca.proj.tutorial.calibration_pipeline( orca.proj.tutorial.start_time, orca.proj.tutorial.end_time)
```

### Processing pipeline steps

**To run with the pipeline:**
```
orca.proj.tutorial.processing_pipeline( CALdate, orca.proj.tutorial.start_time, orca.proj.tutorial.end_time)
```