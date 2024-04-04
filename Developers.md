Star files written out by pytom-match-pick should be easily integratable with other software as it follows RELION star files exactly. Only difference are three column headers with extraction statistics, which are important to maintain from annotations.

The exact headers is this:

```
# Created by the starfile Python package (version x.x.x) at xx:xx:xx on xx/xx/xxxx


data_

loop_
_rlnCoordinateX #1
_rlnCoordinateY #2
_rlnCoordinateZ #3
_rlnAngleRot #4
_rlnAngleTilt #5
_rlnAnglePsi #6
_rlnLCCmax #7
_rlnCutOff #8
_rlnSearchStd #9
_rlnDetectorPixelSize #10
_rlnMicrographName #11
```