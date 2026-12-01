package pre_pkg_main_sim 
 module ChemicalDetector {
	connection Vehicle on gas to ctrl_ref1 on gas ( _async )
	connection ctrl_ref1 on turn to ctrl_ref0 on turn ( _async )
	connection ctrl_ref1 on stop to ctrl_ref0 on stop
	connection Vehicle on obstacle to ctrl_ref0 on obstacle ( _async )
	connection ctrl_ref0 on flag to Vehicle on flag ( _async )
	connection ctrl_ref1 on resume to ctrl_ref0 on resume
	connection Vehicle on odometer to ctrl_ref0 on odometer ( _async )
	robotic platform Vehicle {
		provides Operations event flag
		event gas : Seq( GasSensor )
		event obstacle : Loc
		event odometer : real
	}
 
	cref ctrl_ref0 = pre_pkg__sim::MicroController 
	cref ctrl_ref1 = pre_pkg__sim::MainController
	cycleDef cycle == 1
}

interface Operations {
	move(   lv : real , a : Angle)
	randomWalk() 
shortRandomWalk()
}

enumeration Status {  noGas gasD } 
import sequence_toolkit::*
enumeration Angle { Left Right Back Front }
datatype GasSensor {
	c : Chem  
	i : Intensity
}
type Chem
type Intensity   

enumeration Loc { left right front  }
//Analyze whether there is gas or not
function analysis( gs : Seq( GasSensor )) : Status {
}
function goreq(  i1 : Intensity , i2 : Intensity) : boolean {
}

//Return the highest intensity
function intensity( gs : Seq( GasSensor )) : Intensity {
	precondition size ( gs ) > 0
	postcondition forall x : nat | 0 <= x /\ x <= size ( gs ) @ goreq ( result ,
	gs [ x ] . i )
	postcondition exists y: nat | 0 <= y /\ y <= size (gs) @ result == gs[y].i
}
function location( gs : Seq( GasSensor )) : Angle {
	precondition size ( gs ) > 0
	postcondition exists x : nat | 0 <= x /\ x <= size ( gs ) @ gs [ x ] . i ==
	intensity ( gs ) /\ result == angle ( x )
}
function angle( x : nat) : Angle { 
}

function card(A:Set(?X)): nat {
}