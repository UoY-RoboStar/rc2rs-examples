package pre_pkg__sim 
import pre_pkg_main_sim::*
interface I_events_normal_GasAnalysis_GasDetected_t8_op_outEvs_1 {
	event stop
}

interface req_normal_GasAnalysis_GasDetected_t9a_op_localVars_2 {
	var gs : Seq( GasSensor )
}

interface I_events_normal_GasAnalysis_GasDetected_t9a_op_outEvs_2 {
	event turn : Angle
}

interface I_events_normal_GasAnalysis_Analysis_t3_op_outEvs_3 {
	event resume
}

interface I_clone_normal_GasAnalysis_Analysis_t3_op_softwareOps_GasAnalysis {
	clone_normal_GasAnalysis_Analysis_t3_op ( )
}

interface I_inpEvs_GasAnalysis {
	event gas : Seq( GasSensor )
}

interface I_clone_normal_GasAnalysis_GasDetected_t8_op_softwareOps_GasAnalysis {
	clone_normal_GasAnalysis_GasDetected_t8_op ( )
}

interface IctrEvars_GasAnalysis {
	var gasF : boolean = true
}

interface I_clone_normal_GasAnalysis_GasDetected_t9a_op_softwareOps_GasAnalysis {
	clone_normal_GasAnalysis_GasDetected_t9a_op ( )
}

interface I_outEvs_GasAnalysis{
	event turn : Angle
	event stop
	event resume
}

stm GasAnalysis {
	uses IctrEvars_GasAnalysis requires I_clone_normal_GasAnalysis_GasDetected_t8_op_softwareOps_GasAnalysis requires I_clone_normal_GasAnalysis_GasDetected_t9a_op_softwareOps_GasAnalysis requires I_clone_normal_GasAnalysis_Analysis_t3_op_softwareOps_GasAnalysis var gs : Seq( GasSensor )
	const thr : Intensity
	input context { uses I_inpEvs_GasAnalysis }
	output context { uses I_outEvs_GasAnalysis}
	cycleDef cycle == 1
	initial i1
	state NoGas {
		initial i
		state EmptyCycle {
		}
		transition tNoGas {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_GasAnalysis_NoGas_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( true /\ ( ( $ gas  /\ gasF ) ) )
			action exec ; gasF = true
		}
	}
	state Analysis {
		initial i
		state EmptyCycle {
		}
		transition tAnalysis {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_GasAnalysis_Analysis_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( ( analysis ( gs ) == Status :: noGas ) \/ ( analysis ( gs ) == Status :: gasD ) )
			action exec ; gasF = true
		}
	}
	state GasDetected {
		initial i
		state EmptyCycle {
		}
		transition tGasDetected {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_GasAnalysis_GasDetected_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( ( goreq ( intensity ( gs ) , thr ) ) \/ ( not goreq ( intensity ( gs ) , thr ) ) )
			action exec ; gasF = true
		}
	}
	final j1
	state Reading {
		initial i
		state EmptyCycle {
		}
		transition tReading {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_GasAnalysis_Reading_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( true /\ ( ( $ gas  /\ gasF ) ) )
			action exec ; gasF = true
		}
	}
	transition t1 {
		from i1
		to NoGas
	}
	transition t2 {
		from NoGas
		to Analysis
		condition ( $ gas ? gs /\ gasF )
		action gasF = false
	}
	transition t3 {
		from Analysis
		to NoGas
		condition analysis ( gs ) == Status :: noGas
		action clone_normal_GasAnalysis_Analysis_t3_op ( )
	}
	transition t4 {
		from Analysis
		to GasDetected
		condition analysis ( gs ) == Status :: gasD
	}
	transition t8 {
		from GasDetected
		to j1
		condition goreq ( intensity ( gs ) , thr )
		action clone_normal_GasAnalysis_GasDetected_t8_op ( )
	}
	transition t9a {
		from GasDetected
		to Reading
		condition not goreq ( intensity ( gs ) , thr )
		action clone_normal_GasAnalysis_GasDetected_t9a_op ( )
	}
	transition t0 {
		from Reading
		to Analysis
		condition ( $ gas ? gs /\ gasF )
		action gasF = false
	}
}

operation clone_normal_GasAnalysis_GasDetected_t8_op ( ) {
	requires IctrEvars_GasAnalysis initial i
	final f
	transition t {
		from i
		to f
		action $ stop
	}
	input context { }
	output context { uses I_events_normal_GasAnalysis_GasDetected_t8_op_outEvs_1 }
}

operation clone_normal_GasAnalysis_GasDetected_t9a_op ( ) {
	requires req_normal_GasAnalysis_GasDetected_t9a_op_localVars_2 requires IctrEvars_GasAnalysis initial i
	final f
	transition t {
		from i
		to f
		action $ turn ! location ( gs )
	}
	input context { }
	output context { uses I_events_normal_GasAnalysis_GasDetected_t9a_op_outEvs_2 }
}

operation clone_normal_GasAnalysis_Analysis_t3_op ( ) {
	requires IctrEvars_GasAnalysis initial i
	final f
	transition t {
		from i
		to f
		action $ resume
	}
	input context { }
	output context { uses I_events_normal_GasAnalysis_Analysis_t3_op_outEvs_3 }
}

