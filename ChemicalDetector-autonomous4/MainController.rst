package pre_pkg__sim import pre_pkg_main_sim::*
controller MainController {
	event turn : Angle
	event stop
	event resume
	event gas : Seq( GasSensor )
	
	opref MainController_ref_clone_normal_GasAnalysis_GasDetected_t8_op = pre_pkg__sim::clone_normal_GasAnalysis_GasDetected_t8_op
	opref MainController_ref_clone_normal_GasAnalysis_GasDetected_t9a_op = pre_pkg__sim::clone_normal_GasAnalysis_GasDetected_t9a_op
	opref MainController_ref_clone_normal_GasAnalysis_Analysis_t3_op = pre_pkg__sim::clone_normal_GasAnalysis_Analysis_t3_op
	sref stm_ref0 = pre_pkg__sim::GasAnalysis
	connection MainController on gas to stm_ref0 on gas
	connection stm_ref0 on turn to MainController on turn
	connection stm_ref0 on stop to MainController on stop
	connection stm_ref0 on resume to MainController on resume
	cycleDef cycle == 1
}
 
