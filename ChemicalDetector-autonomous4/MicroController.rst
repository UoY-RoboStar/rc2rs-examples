package pre_pkg__sim import pre_pkg_main_sim::*

controller MicroController {
	requires Operations event turn : Angle
	event obstacle : Loc
	event flag
	event stop
	event resume
	event odometer : real
	opref MicroController_ref_clone_normal_Movement_Found_entry = pre_pkg__sim::clone_normal_Movement_Found_entry
	opref MicroController_ref_clone_normal_Movement_Avoiding_entry = pre_pkg__sim::clone_normal_Movement_Avoiding_entry
	opref MicroController_ref_clone_normal_Movement_TryingAgain_t10_op = pre_pkg__sim::clone_normal_Movement_TryingAgain_t10_op
	opref MicroController_ref_clone_normal_Movement_GettingOut_entry = pre_pkg__sim::clone_normal_Movement_GettingOut_entry
	opref MicroController_ref_clone_normal_Movement_Waiting_entry = pre_pkg__sim::clone_normal_Movement_Waiting_entry
	opref MicroController_ref_clone_normal_Movement_TryingAgain_t11_op = pre_pkg__sim::clone_normal_Movement_TryingAgain_t11_op
	opref MicroController_ref_clone_waitOp_6 = pre_pkg__sim::clone_waitOp_6
	opref MicroController_ref_clone_waitOp_7 = pre_pkg__sim::clone_waitOp_7
	opref MicroController_ref_clone_normal_Movement_Found_entry_j_2_2_t_2_2_op_8 = pre_pkg__sim::clone_normal_Movement_Found_entry_j_2_2_t_2_2_op_8
	opref MicroController_ref_clone_waitOp_9 = pre_pkg__sim::clone_waitOp_9
	opref MicroController_ref_clone_waitOp_10 = pre_pkg__sim::clone_waitOp_10
	opref MicroController_ref_clone_normal_Movement_Avoiding_entry_j_3_3_t_3_3_op_11 = pre_pkg__sim::clone_normal_Movement_Avoiding_entry_j_3_3_t_3_3_op_11
	opref MicroController_ref_clone_normal_Movement_Avoiding_entry_i_t_op_12 = pre_pkg__sim::clone_normal_Movement_Avoiding_entry_i_t_op_12
	sref stm_ref0 = pre_pkg__sim::Movement
	connection MicroController on turn to stm_ref0 on turn
	connection MicroController on obstacle to stm_ref0 on obstacle
	connection stm_ref0 on flag to MicroController on flag
	connection MicroController on resume to stm_ref0 on resume
	//connection stm_ref0 on stop to MicroController on stop
	connection MicroController on stop to stm_ref0  on stop
	connection MicroController on odometer to stm_ref0 on odometer
	cycleDef cycle == 1
}

 