# Meeting Coordiantes
* BlueJeans: https://bluejeans.com/737238029
* March 10, 2021, 10 am Eastern time

# Agenda
* Theory updates
* [elSpectro updates](https://wm1693.box.com/s/t93nrn9i3sk15y65ekgpv5sejtho4cls) - Derek
* Transition to simulations for collaboration proposals: [Call for Collaboration Proposals  for Detectors at the EIC](https://www.bnl.gov/eic/CFC.php) with proposal deadline Dec 1, 2021
* Several parallel collaboration forming efforts, likely all have their own simulation frameworks:
  1. February 21: [ECCE kickoff workshop](https://www.ecce-eic.org/feb-21-workshop) i.e. IP8 (sPHENIX -> EIC)
  2. March 12-13: [Kick-off Meeting for an EIC Detector at IP6 (EIC@IP6)](https://indico.bnl.gov/event/10825/)
  3. March 17-19: [Science and Instrumentation of the Second Interaction Region for the EIC](https://indico.bnl.gov/event/10677/)
* Also March 15-16: Detector agnostic [EIC Calorimetry meeting](https://indico.phy.ornl.gov/event/38/)

# Minutes
* The JPAC group has been focused on the COMPASS eta-pi studies recently, so we'll wait for a future meeting to discuss the semi-inclusive calculations
* Derek gave a detailed presentation of his light-weight implementation of eic-smear and results for all the beam energy configurations with the XYZ elSpectro generators.  There was some discussion about how to blend low/high energy models from jpacPhoto, which would require some interpolation in the intermediate W regions
* In terms of observables we're aiming to measure we also discussed some relevant: 
  * linear polarization: available if detecting e- in the central detector (limited to larger Q^2)
  * circular polarization: larger acceptance at low-Q^2 in the backward tagger
  * dsigma/dt: may require measurement of recoil proton (or neutron) for good resolution on t
  * All these scenarios will need to be studied in future simulations, likely with the detector-specific geometries
* Detector proposal kickoff meetings: We discussed the recent and upcoming detector proposal kickoff meetings (linked above).  Daniel, Derek and Justin were invited to present at the 2nd IR workshop after this meeting.  At a future meeting we'll discuss the ongoing development of these proposals and proto-collaborations and how our group might interface with them.