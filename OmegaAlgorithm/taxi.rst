package pre_pkg_taxi_sim import taxi::reached interface I_clone_Turn_4_softwareOps_clone_normal_SwarmTaxisFSM_Coherence_entry {
	clone_Turn_4 ( )
}

interface req_normal_SwarmTaxisFSM_Coherence_entry_softwareOps_clone_normal_SwarmTaxisFSM_Coherence_entry {
	Turn ( )
}

interface req_normal_SwarmTaxisFSM_Coherence_entry_platformOps_clone_normal_SwarmTaxisFSM_Coherence_entry {
	CalcCoherenceHeading ( )
}

interface req_normal_SwarmTaxisFSM_i1_t1_op_clocks {
	clock T
}

interface I_clone_MoveForward_6_softwareOps_clone_normal_SwarmTaxisFSM_Forward_entry {
	clone_MoveForward_6 ( j : real )
}

interface req_normal_SwarmTaxisFSM_Forward_entry_localVars_3 {
	const MoveForwardVal : real
	var reached : boolean
}

interface req_normal_SwarmTaxisFSM_Forward_entry_softwareOps_clone_normal_SwarmTaxisFSM_Forward_entry {
	MoveForward ( j : real )
	UpdateAvoidanceRadius ( )
}

interface I_clone_UpdateAvoidanceRadius_2_softwareOps_clone_normal_SwarmTaxisFSM_Forward_entry {
	clone_UpdateAvoidanceRadius_2 ( )
}

interface I_clone_normal_SwarmTaxisFSM_Forward_entry_i_t_op_3_softwareOps_clone_normal_SwarmTaxisFSM_Forward_entry {
	clone_normal_SwarmTaxisFSM_Forward_entry_i_t_op_3 ( )
}

interface req_normal_SwarmTaxisFSM_Avoidance_entry_platformOps_clone_normal_SwarmTaxisFSM_Avoidance_entry {
	CalcAvoidanceHeading ( )
	CheckIlluminationStatus ( )
	CalcCoherenceHeading ( )
}

interface I_clone_Turn_5_softwareOps_clone_normal_SwarmTaxisFSM_Avoidance_entry {
	clone_Turn_5 ( )
}

interface req_normal_SwarmTaxisFSM_Avoidance_entry_softwareOps_clone_normal_SwarmTaxisFSM_Avoidance_entry {
	Turn ( )
}

interface I_clone_normal_UpdateAvoidanceRadius_S_entry_9_softwareOps_clone_UpdateAvoidanceRadius_2 {
	clone_normal_UpdateAvoidanceRadius_S_entry_9 ( )
}

interface SwarmTaxiOpI_platformOps_clone_UpdateAvoidanceRadius_2 {
	CalcCoherenceHeading ( )
	CalcAvoidanceHeading ( )
	CheckIlluminationStatus ( )
}

interface I_req_normal_SwarmTaxisFSM_Forward_entry_i_t_localVars_6 {
	var reached : boolean
}

interface ITurn_softwareOps_clone_Turn_4 {
	RotateAntiClockwise ( j : real )
	RotateClockwise ( j : real )
}

interface I_clone_normal_Turn_S_entry_10_softwareOps_clone_Turn_4 {
	clone_normal_Turn_S_entry_10 ( )
}

interface SwarmTaxiOpI_platformOps_clone_Turn_4 {
	CalcCoherenceHeading ( )
	CalcAvoidanceHeading ( )
	CheckIlluminationStatus ( )
}

interface SwarmTaxiOpI_platformOps_clone_Turn_5 {
	CalcCoherenceHeading ( )
	CalcAvoidanceHeading ( )
	CheckIlluminationStatus ( )
}

interface ITurn_softwareOps_clone_Turn_5 {
	//RotateAntiClockwise ( j : real )
	//RotateClockwise ( j : real )
}

interface I_clone_normal_Turn_S_entry_8_softwareOps_clone_Turn_5 {
	clone_normal_Turn_S_entry_8 ( )
}

interface I_clone_normal_MoveForward_s1_entry_7_softwareOps_clone_MoveForward_6 {
	clone_normal_MoveForward_s1_entry_7 ( j : real )
}

interface req_normal_MoveForward_s1_entry_localVars_10 {
	var linearSpeed : real , angularSpeed : real
}

interface I_clone_normal_MoveForward_s1_entry_i_t_op_21_softwareOps_clone_normal_MoveForward_s1_entry_7 {
	clone_normal_MoveForward_s1_entry_i_t_op_21 ( j : real )
}

interface I_clone_normal_MoveForward_s1_entry_j_2_9_t_2_9_op_11_softwareOps_clone_normal_MoveForward_s1_entry_7 {
	clone_normal_MoveForward_s1_entry_j_2_9_t_2_9_op_11 ( )
}

interface req_normal_Turn_S_entry_localVars_11 {
	const angularSpeed1 : real , rotate : real
	var desiredTurningDegree : real , angularSpeed : real , degreeTurned : real , reached : boolean , linearSpeed : real , avoidanceRadius : real , illuminated : boolean
}

interface I_clone_RotateAntiClockwise_24_softwareOps_clone_normal_Turn_S_entry_8 {
	clone_RotateAntiClockwise_24 ( j : real )
}

interface I_clone_normal_Turn_S_entry_t_2_12_thenJ__t_2_12_thenTA__op_29_softwareOps_clone_normal_Turn_S_entry_8 {
	clone_normal_Turn_S_entry_t_2_12_thenJ__t_2_12_thenTA__op_29 ( )
}

interface I_clone_normal_Turn_S_entry_j_2_14_t_2_14_op_12_softwareOps_clone_normal_Turn_S_entry_8 {
	clone_normal_Turn_S_entry_j_2_14_t_2_14_op_12 ( )
}

interface I_clone_normal_Turn_S_entry_j_2_13_t_2_13_op_27_softwareOps_clone_normal_Turn_S_entry_8 {
	clone_normal_Turn_S_entry_j_2_13_t_2_13_op_27 ( )
}

interface I_clone_RotateClockwise_22_softwareOps_clone_normal_Turn_S_entry_8 {
	clone_RotateClockwise_22 ( j : real )
}

interface I_clone_normal_Turn_S_entry_t_3_11_thenJ__t_3_11_thenTA__op_26_softwareOps_clone_normal_Turn_S_entry_8 {
	clone_normal_Turn_S_entry_t_3_11_thenJ__t_3_11_thenTA__op_26 ( )
}

interface req_normal_Turn_S_entry_softwareOps_clone_normal_Turn_S_entry_8 {
	RotateAntiClockwise ( j : real )
	RotateClockwise ( j : real )
}

interface I_clone_normal_Turn_S_entry_t_3_11_elseJ__t_3_11_elseTA__op_14_softwareOps_clone_normal_Turn_S_entry_8 {
	clone_normal_Turn_S_entry_t_3_11_elseJ__t_3_11_elseTA__op_14 ( )
}

interface I_clone_normal_Turn_S_entry_j_4_7_t_4_7_op_19_softwareOps_clone_normal_Turn_S_entry_8 {
	clone_normal_Turn_S_entry_j_4_7_t_4_7_op_19 ( )
}

interface I_clone_normal_Turn_S_entry_t_2_12_elseJ__t_2_12_elseTA__op_20_softwareOps_clone_normal_Turn_S_entry_8 {
	clone_normal_Turn_S_entry_t_2_12_elseJ__t_2_12_elseTA__op_20 ( )
}

interface I_clone_normal_UpdateAvoidanceRadius_S_entry_t_2_8_thenJ__t_2_8_thenTA__op_28_softwareOps_clone_normal_UpdateAvoidanceRadius_S_entry_9 {
	clone_normal_UpdateAvoidanceRadius_S_entry_t_2_8_thenJ__t_2_8_thenTA__op_28 ( )
}

interface I_clone_normal_UpdateAvoidanceRadius_S_entry_t_2_8_elseJ__t_2_8_elseTA__op_13_softwareOps_clone_normal_UpdateAvoidanceRadius_S_entry_9 {
	clone_normal_UpdateAvoidanceRadius_S_entry_t_2_8_elseJ__t_2_8_elseTA__op_13 ( )
}

interface req_normal_UpdateAvoidanceRadius_S_entry_platformOps_clone_normal_UpdateAvoidanceRadius_S_entry_9 {
	CheckIlluminationStatus ( )
}

interface req_normal_UpdateAvoidanceRadius_S_entry_localVars_12 {
	const avoidanceRadius1 : real , avoidanceRadius2 : real
	var avoidanceRadius : real , illuminated : boolean
}

interface I_clone_normal_Turn_S_entry_t_3_11_thenJ__t_3_11_thenTA__op_32_softwareOps_clone_normal_Turn_S_entry_10 {
	clone_normal_Turn_S_entry_t_3_11_thenJ__t_3_11_thenTA__op_32 ( )
}

interface req_normal_Turn_S_entry_softwareOps_clone_normal_Turn_S_entry_10 {
	RotateAntiClockwise ( j : real )
	RotateClockwise ( j : real )
}

interface I_clone_normal_Turn_S_entry_j_4_7_t_4_7_op_15_softwareOps_clone_normal_Turn_S_entry_10 {
	clone_normal_Turn_S_entry_j_4_7_t_4_7_op_15 ( )
}

interface I_clone_normal_Turn_S_entry_j_2_14_t_2_14_op_23_softwareOps_clone_normal_Turn_S_entry_10 {
	clone_normal_Turn_S_entry_j_2_14_t_2_14_op_23 ( )
}

interface I_clone_normal_Turn_S_entry_t_2_12_thenJ__t_2_12_thenTA__op_18_softwareOps_clone_normal_Turn_S_entry_10 {
	clone_normal_Turn_S_entry_t_2_12_thenJ__t_2_12_thenTA__op_18 ( )
}

interface I_clone_RotateAntiClockwise_16_softwareOps_clone_normal_Turn_S_entry_10 {
	clone_RotateAntiClockwise_16 ( j : real )
}

interface I_clone_RotateClockwise_17_softwareOps_clone_normal_Turn_S_entry_10 {
	clone_RotateClockwise_17 ( j : real )
}

interface I_clone_normal_Turn_S_entry_j_2_13_t_2_13_op_25_softwareOps_clone_normal_Turn_S_entry_10 {
	clone_normal_Turn_S_entry_j_2_13_t_2_13_op_25 ( )
}

interface I_clone_normal_Turn_S_entry_t_2_12_elseJ__t_2_12_elseTA__op_30_softwareOps_clone_normal_Turn_S_entry_10 {
	clone_normal_Turn_S_entry_t_2_12_elseJ__t_2_12_elseTA__op_30 ( )
}

interface I_clone_normal_Turn_S_entry_t_3_11_elseJ__t_3_11_elseTA__op_31_softwareOps_clone_normal_Turn_S_entry_10 {
	clone_normal_Turn_S_entry_t_3_11_elseJ__t_3_11_elseTA__op_31 ( )
}

interface req_normal_Turn_S_entry_localVars_13 {
	const angularSpeed1 : real , rotate : real
	var desiredTurningDegree : real , angularSpeed : real , degreeTurned : real , reached : boolean , linearSpeed : real , avoidanceRadius : real , illuminated : boolean
}

interface I_req_normal_MoveForward_s1_entry_j_2_9_t_2_9_localVars_14 {
	var angularSpeed : real
}

interface I_req_normal_Turn_S_entry_j_2_14_t_2_14_localVars_15 {
	var degreeTurned : real
}

interface I_req_normal_UpdateAvoidanceRadius_S_entry_t_2_8_elseJ__t_2_8_elseTA__localVars_16 {
	const avoidanceRadius1 : real
	var avoidanceRadius : real
}

interface I_req_normal_Turn_S_entry_j_4_7_t_4_7_localVars_18 {
	const angularSpeed1 : real
	var degreeTurned : real , angularSpeed : real
}

interface SwarmTaxiVarsI_localVars_19 {
	var linearSpeed : real , angularSpeed : real , reached : boolean , desiredTurningDegree : real , degreeTurned : real , avoidanceRadius : real , illuminated : boolean
}

interface I_clone_normal_RotateAntiClockwise_s1_entry_35_softwareOps_clone_RotateAntiClockwise_16 {
	clone_normal_RotateAntiClockwise_s1_entry_35 ( j : real )
}

interface I_clone_normal_RotateClockwise_s1_entry_36_softwareOps_clone_RotateClockwise_17 {
	clone_normal_RotateClockwise_s1_entry_36 ( j : real )
}

interface I_req_normal_Turn_S_entry_t_2_12_thenJ__t_2_12_thenTA__localVars_21 {
	var reached : boolean
}

interface I_req_normal_Turn_S_entry_j_4_7_t_4_7_localVars_22 {
	const angularSpeed1 : real
	var degreeTurned : real , angularSpeed : real
}

interface I_req_normal_MoveForward_s1_entry_i_t_localVars_24 {
	var linearSpeed : real
}

interface I_clone_normal_RotateClockwise_s1_entry_33_softwareOps_clone_RotateClockwise_22 {
	clone_normal_RotateClockwise_s1_entry_33 ( j : real )
}

interface I_req_normal_Turn_S_entry_j_2_14_t_2_14_localVars_26 {
	var degreeTurned : real
}

interface SwarmTaxiVarsI_localVars_27 {
	var linearSpeed : real , angularSpeed : real , reached : boolean , desiredTurningDegree : real , degreeTurned : real , avoidanceRadius : real , illuminated : boolean
}

interface I_clone_normal_RotateAntiClockwise_s1_entry_34_softwareOps_clone_RotateAntiClockwise_24 {
	clone_normal_RotateAntiClockwise_s1_entry_34 ( j : real )
}

interface I_req_normal_Turn_S_entry_j_2_13_t_2_13_localVars_28 {
	var degreeTurned : real
}

interface I_req_normal_Turn_S_entry_t_3_11_thenJ__t_3_11_thenTA__localVars_29 {
	var reached : boolean
}

interface I_req_normal_Turn_S_entry_j_2_13_t_2_13_localVars_30 {
	var degreeTurned : real
}

interface I_req_normal_UpdateAvoidanceRadius_S_entry_t_2_8_thenJ__t_2_8_thenTA__localVars_31 {
	const avoidanceRadius2 : real
	var avoidanceRadius : real
}

interface I_req_normal_Turn_S_entry_t_2_12_thenJ__t_2_12_thenTA__localVars_32 {
	var reached : boolean
}

interface I_req_normal_Turn_S_entry_t_3_11_thenJ__t_3_11_thenTA__localVars_35 {
	var reached : boolean
}

interface req_normal_RotateClockwise_s1_entry_localVars_36 {
	var linearSpeed : real , angularSpeed : real
}

interface I_clone_normal_RotateClockwise_s1_entry_i_t_op_38_softwareOps_clone_normal_RotateClockwise_s1_entry_33 {
	clone_normal_RotateClockwise_s1_entry_i_t_op_38 ( )
}

interface I_clone_normal_RotateClockwise_s1_entry_j_2_2_t_2_2_op_40_softwareOps_clone_normal_RotateClockwise_s1_entry_33 {
	clone_normal_RotateClockwise_s1_entry_j_2_2_t_2_2_op_40 ( j : real )
}

interface I_clone_normal_RotateAntiClockwise_s1_entry_j_2_6_t_2_6_op_42_softwareOps_clone_normal_RotateAntiClockwise_s1_entry_34 {
	clone_normal_RotateAntiClockwise_s1_entry_j_2_6_t_2_6_op_42 ( j : real )
}

interface req_normal_RotateAntiClockwise_s1_entry_localVars_37 {
	var angularSpeed : real , linearSpeed : real
}

interface I_clone_normal_RotateAntiClockwise_s1_entry_i_t_op_39_softwareOps_clone_normal_RotateAntiClockwise_s1_entry_34 {
	clone_normal_RotateAntiClockwise_s1_entry_i_t_op_39 ( )
}

interface I_clone_normal_RotateAntiClockwise_s1_entry_j_2_6_t_2_6_op_44_softwareOps_clone_normal_RotateAntiClockwise_s1_entry_35 {
	clone_normal_RotateAntiClockwise_s1_entry_j_2_6_t_2_6_op_44 ( j : real )
}

interface req_normal_RotateAntiClockwise_s1_entry_localVars_38 {
	var angularSpeed : real , linearSpeed : real
}

interface I_clone_normal_RotateAntiClockwise_s1_entry_i_t_op_43_softwareOps_clone_normal_RotateAntiClockwise_s1_entry_35 {
	clone_normal_RotateAntiClockwise_s1_entry_i_t_op_43 ( )
}

interface req_normal_RotateClockwise_s1_entry_localVars_39 {
	var linearSpeed : real , angularSpeed : real
}

interface I_clone_normal_RotateClockwise_s1_entry_i_t_op_37_softwareOps_clone_normal_RotateClockwise_s1_entry_36 {
	clone_normal_RotateClockwise_s1_entry_i_t_op_37 ( )
}

interface I_clone_normal_RotateClockwise_s1_entry_j_2_2_t_2_2_op_41_softwareOps_clone_normal_RotateClockwise_s1_entry_36 {
	clone_normal_RotateClockwise_s1_entry_j_2_2_t_2_2_op_41 ( j : real )
}

interface I_req_normal_RotateClockwise_s1_entry_i_t_localVars_40 {
	var linearSpeed : real
}

interface I_req_normal_RotateClockwise_s1_entry_i_t_localVars_41 {
	var linearSpeed : real
}

interface I_req_normal_RotateAntiClockwise_s1_entry_i_t_localVars_42 {
	var linearSpeed : real
}

interface I_req_normal_RotateClockwise_s1_entry_j_2_2_t_2_2_localVars_43 {
	var angularSpeed : real
}

interface I_req_normal_RotateClockwise_s1_entry_j_2_2_t_2_2_localVars_44 {
	var angularSpeed : real
}

interface I_req_normal_RotateAntiClockwise_s1_entry_j_2_6_t_2_6_localVars_45 {
	var angularSpeed : real
}

interface I_req_normal_RotateAntiClockwise_s1_entry_i_t_localVars_46 {
	var linearSpeed : real
}

interface I_req_normal_RotateAntiClockwise_s1_entry_j_2_6_t_2_6_localVars_47 {
	var angularSpeed : real
}

interface ISoftOps_softwareOps_SwarmTaxisFSM {
	Turn ( )
	RotateAntiClockwise ( j : real )
	MoveForward ( j : real )
	RotateClockwise ( j : real )
	UpdateAvoidanceRadius ( )
}

interface I_clone_normal_SwarmTaxisFSM_Coherence_entry_softwareOps_SwarmTaxisFSM {
	clone_normal_SwarmTaxisFSM_Coherence_entry ( )
}

interface I_clone_normal_SwarmTaxisFSM_Forward_entry_softwareOps_SwarmTaxisFSM {
	clone_normal_SwarmTaxisFSM_Forward_entry ( )
}

interface I_clone_normal_SwarmTaxisFSM_Avoidance_entry_softwareOps_SwarmTaxisFSM {
	clone_normal_SwarmTaxisFSM_Avoidance_entry ( )
}

interface SwarmTaxiEventsI_inpEvs_SwarmTaxisFSM {
	event anyRobotToAvoid
}

interface SwarmTaxiVarsI_usedVars_SwarmTaxisFSM {
	var linearSpeed : real
	var angularSpeed : real
	var reached : boolean
	var desiredTurningDegree : real
	var degreeTurned : real
	var avoidanceRadius : real
	var illuminated : boolean
}

interface SwarmTaxiOpI_platformOps_SwarmTaxisFSM {
	CalcCoherenceHeading ( )
	CalcAvoidanceHeading ( )
	CheckIlluminationStatus ( )
}

interface IctrEvars_SwarmTaxisFSM {
	var anyRobotToAvoidF : boolean = true
}

interface I_clone_normal_SwarmTaxisFSM_i1_t1_op_softwareOps_SwarmTaxisFSM {
	clone_normal_SwarmTaxisFSM_i1_t1_op ( )
}

interface SwarmTaxiOpI {
   
    CalcCoherenceHeading()
    CalcAvoidanceHeading()
    CheckIlluminationStatus()
  
}
 
controller ctrlTaxi {
	requires SwarmTaxiOpI 
	opref ctrlTaxi_ref_clone_normal_SwarmTaxisFSM_Coherence_entry = clone_normal_SwarmTaxisFSM_Coherence_entry
	opref ctrlTaxi_ref_clone_normal_SwarmTaxisFSM_i1_t1_op = clone_normal_SwarmTaxisFSM_i1_t1_op
	opref ctrlTaxi_ref_clone_normal_SwarmTaxisFSM_Forward_entry = clone_normal_SwarmTaxisFSM_Forward_entry
	opref ctrlTaxi_ref_clone_normal_SwarmTaxisFSM_Avoidance_entry = clone_normal_SwarmTaxisFSM_Avoidance_entry
	opref ctrlTaxi_ref_clone_UpdateAvoidanceRadius_2 = clone_UpdateAvoidanceRadius_2
	opref ctrlTaxi_ref_clone_normal_SwarmTaxisFSM_Forward_entry_i_t_op_3 = clone_normal_SwarmTaxisFSM_Forward_entry_i_t_op_3
	opref ctrlTaxi_ref_clone_Turn_4 = clone_Turn_4
	opref ctrlTaxi_ref_clone_Turn_5 = clone_Turn_5
	opref ctrlTaxi_ref_clone_MoveForward_6 = clone_MoveForward_6
	opref ctrlTaxi_ref_clone_normal_MoveForward_s1_entry_7 = clone_normal_MoveForward_s1_entry_7
	opref ctrlTaxi_ref_clone_normal_Turn_S_entry_8 = clone_normal_Turn_S_entry_8
	opref ctrlTaxi_ref_clone_normal_UpdateAvoidanceRadius_S_entry_9 = clone_normal_UpdateAvoidanceRadius_S_entry_9
	opref ctrlTaxi_ref_clone_normal_Turn_S_entry_10 = clone_normal_Turn_S_entry_10
	opref ctrlTaxi_ref_clone_normal_MoveForward_s1_entry_j_2_9_t_2_9_op_11 = clone_normal_MoveForward_s1_entry_j_2_9_t_2_9_op_11
	opref ctrlTaxi_ref_clone_normal_Turn_S_entry_j_2_14_t_2_14_op_12 = clone_normal_Turn_S_entry_j_2_14_t_2_14_op_12
	opref ctrlTaxi_ref_clone_normal_UpdateAvoidanceRadius_S_entry_t_2_8_elseJ__t_2_8_elseTA__op_13 = clone_normal_UpdateAvoidanceRadius_S_entry_t_2_8_elseJ__t_2_8_elseTA__op_13
	opref ctrlTaxi_ref_clone_normal_Turn_S_entry_t_3_11_elseJ__t_3_11_elseTA__op_14 = clone_normal_Turn_S_entry_t_3_11_elseJ__t_3_11_elseTA__op_14
	opref ctrlTaxi_ref_clone_normal_Turn_S_entry_j_4_7_t_4_7_op_15 = clone_normal_Turn_S_entry_j_4_7_t_4_7_op_15
	opref ctrlTaxi_ref_clone_RotateAntiClockwise_16 = clone_RotateAntiClockwise_16
	opref ctrlTaxi_ref_clone_RotateClockwise_17 = clone_RotateClockwise_17
	opref ctrlTaxi_ref_clone_normal_Turn_S_entry_t_2_12_thenJ__t_2_12_thenTA__op_18 = clone_normal_Turn_S_entry_t_2_12_thenJ__t_2_12_thenTA__op_18
	opref ctrlTaxi_ref_clone_normal_Turn_S_entry_j_4_7_t_4_7_op_19 = clone_normal_Turn_S_entry_j_4_7_t_4_7_op_19
	opref ctrlTaxi_ref_clone_normal_Turn_S_entry_t_2_12_elseJ__t_2_12_elseTA__op_20 = clone_normal_Turn_S_entry_t_2_12_elseJ__t_2_12_elseTA__op_20
	opref ctrlTaxi_ref_clone_normal_MoveForward_s1_entry_i_t_op_21 = clone_normal_MoveForward_s1_entry_i_t_op_21
	opref ctrlTaxi_ref_clone_RotateClockwise_22 = clone_RotateClockwise_22
	opref ctrlTaxi_ref_clone_normal_Turn_S_entry_j_2_14_t_2_14_op_23 = clone_normal_Turn_S_entry_j_2_14_t_2_14_op_23
	opref ctrlTaxi_ref_clone_RotateAntiClockwise_24 = clone_RotateAntiClockwise_24
	opref ctrlTaxi_ref_clone_normal_Turn_S_entry_j_2_13_t_2_13_op_25 = clone_normal_Turn_S_entry_j_2_13_t_2_13_op_25
	opref ctrlTaxi_ref_clone_normal_Turn_S_entry_t_3_11_thenJ__t_3_11_thenTA__op_26 = clone_normal_Turn_S_entry_t_3_11_thenJ__t_3_11_thenTA__op_26
	opref ctrlTaxi_ref_clone_normal_Turn_S_entry_j_2_13_t_2_13_op_27 = clone_normal_Turn_S_entry_j_2_13_t_2_13_op_27
	opref ctrlTaxi_ref_clone_normal_UpdateAvoidanceRadius_S_entry_t_2_8_thenJ__t_2_8_thenTA__op_28 = clone_normal_UpdateAvoidanceRadius_S_entry_t_2_8_thenJ__t_2_8_thenTA__op_28
	opref ctrlTaxi_ref_clone_normal_Turn_S_entry_t_2_12_thenJ__t_2_12_thenTA__op_29 = clone_normal_Turn_S_entry_t_2_12_thenJ__t_2_12_thenTA__op_29
	opref ctrlTaxi_ref_clone_normal_Turn_S_entry_t_2_12_elseJ__t_2_12_elseTA__op_30 = clone_normal_Turn_S_entry_t_2_12_elseJ__t_2_12_elseTA__op_30
	opref ctrlTaxi_ref_clone_normal_Turn_S_entry_t_3_11_elseJ__t_3_11_elseTA__op_31 = clone_normal_Turn_S_entry_t_3_11_elseJ__t_3_11_elseTA__op_31
	opref ctrlTaxi_ref_clone_normal_Turn_S_entry_t_3_11_thenJ__t_3_11_thenTA__op_32 = clone_normal_Turn_S_entry_t_3_11_thenJ__t_3_11_thenTA__op_32
	opref ctrlTaxi_ref_clone_normal_RotateClockwise_s1_entry_33 = clone_normal_RotateClockwise_s1_entry_33
	opref ctrlTaxi_ref_clone_normal_RotateAntiClockwise_s1_entry_34 = clone_normal_RotateAntiClockwise_s1_entry_34
	opref ctrlTaxi_ref_clone_normal_RotateAntiClockwise_s1_entry_35 = clone_normal_RotateAntiClockwise_s1_entry_35
	opref ctrlTaxi_ref_clone_normal_RotateClockwise_s1_entry_36 = clone_normal_RotateClockwise_s1_entry_36
	opref ctrlTaxi_ref_clone_normal_RotateClockwise_s1_entry_i_t_op_37 = clone_normal_RotateClockwise_s1_entry_i_t_op_37
	opref ctrlTaxi_ref_clone_normal_RotateClockwise_s1_entry_i_t_op_38 = clone_normal_RotateClockwise_s1_entry_i_t_op_38
	opref ctrlTaxi_ref_clone_normal_RotateAntiClockwise_s1_entry_i_t_op_39 = clone_normal_RotateAntiClockwise_s1_entry_i_t_op_39
	opref ctrlTaxi_ref_clone_normal_RotateClockwise_s1_entry_j_2_2_t_2_2_op_40 = clone_normal_RotateClockwise_s1_entry_j_2_2_t_2_2_op_40
	opref ctrlTaxi_ref_clone_normal_RotateClockwise_s1_entry_j_2_2_t_2_2_op_41 = clone_normal_RotateClockwise_s1_entry_j_2_2_t_2_2_op_41
	opref ctrlTaxi_ref_clone_normal_RotateAntiClockwise_s1_entry_j_2_6_t_2_6_op_42 = clone_normal_RotateAntiClockwise_s1_entry_j_2_6_t_2_6_op_42
	opref ctrlTaxi_ref_clone_normal_RotateAntiClockwise_s1_entry_i_t_op_43 = clone_normal_RotateAntiClockwise_s1_entry_i_t_op_43
	opref ctrlTaxi_ref_clone_normal_RotateAntiClockwise_s1_entry_j_2_6_t_2_6_op_44 = clone_normal_RotateAntiClockwise_s1_entry_j_2_6_t_2_6_op_44
	sref stm1 = SwarmTaxisFSM
	 connection ctrlTaxi on anyRobotToAvoid to stm1 on anyRobotToAvoid
	 uses SwarmTaxiEventsI_inpEvs_SwarmTaxisFSM
	cycleDef cycle == 1
}

stm SwarmTaxisFSM {
	uses SwarmTaxiVarsI_usedVars_SwarmTaxisFSM 
	uses IctrEvars_SwarmTaxisFSM 
	//requires ISoftOps_softwareOps_SwarmTaxisFSM 
	requires I_clone_normal_SwarmTaxisFSM_Coherence_entry_softwareOps_SwarmTaxisFSM 
	requires I_clone_normal_SwarmTaxisFSM_i1_t1_op_softwareOps_SwarmTaxisFSM 
	requires I_clone_normal_SwarmTaxisFSM_Forward_entry_softwareOps_SwarmTaxisFSM 
	requires I_clone_normal_SwarmTaxisFSM_Avoidance_entry_softwareOps_SwarmTaxisFSM 
	const MoveForwardVal : real
	clock T
	input context { uses SwarmTaxiEventsI_inpEvs_SwarmTaxisFSM }
	output context { requires SwarmTaxiOpI_platformOps_SwarmTaxisFSM }
	cycleDef cycle == 1
	initial i1
	state Forward {
		initial i
		state EmptyCycle {
		}
		transition tForward {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_SwarmTaxisFSM_Forward_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( ( true /\ ( ( $ anyRobotToAvoid /\ anyRobotToAvoidF ) ) ) \/ ( since ( T ) > 1 ) )
			action exec ; anyRobotToAvoidF = true
		}
		entry clone_normal_SwarmTaxisFSM_Forward_entry ( )
	}
	state Coherence {
		initial i
		state EmptyCycle {
		}
		transition tCoherence {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_SwarmTaxisFSM_Coherence_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( reached == true )
			action exec ; anyRobotToAvoidF = true
		}
		entry clone_normal_SwarmTaxisFSM_Coherence_entry ( )
	}
	state Avoidance {
		initial i
		state EmptyCycle {
		}
		transition tAvoidance {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_SwarmTaxisFSM_Avoidance_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not( reached == true ) 
			action exec ; anyRobotToAvoidF = true
		}
		entry clone_normal_SwarmTaxisFSM_Avoidance_entry ( )
	}
	transition t1 {
		from i1
		to Forward
		action clone_normal_SwarmTaxisFSM_i1_t1_op ( )
	}
	transition t3 {
		from Forward
		to Avoidance
		condition ( $ anyRobotToAvoid /\ anyRobotToAvoidF )
		action anyRobotToAvoidF = false //added
	}
	transition t2 {
		from Forward
		to Coherence
		condition since ( T ) > 1
	}
	transition t4 {
		from Coherence
		to Forward
		# T
		condition reached == true
	}
	transition t0 {
		from Avoidance
		to Forward
		# T
		condition reached == true
	}
}

operation clone_normal_SwarmTaxisFSM_Coherence_entry ( ) {
	//requires req_normal_SwarmTaxisFSM_Coherence_entry_softwareOps_clone_normal_SwarmTaxisFSM_Coherence_entry 
	requires SwarmTaxiVarsI_usedVars_SwarmTaxisFSM
	requires I_clone_Turn_4_softwareOps_clone_normal_SwarmTaxisFSM_Coherence_entry requires IctrEvars_SwarmTaxisFSM initial i
	junction j_2_4
	final f
	transition t {
		from i
		to j_2_4
		action $ CalcCoherenceHeading ( )
	}
	transition t_2_4 {
		from j_2_4
		to f
		action clone_Turn_4 ( )
	}
	input context { }
	output context { 
		//requires req_normal_SwarmTaxisFSM_Coherence_entry_platformOps_clone_normal_SwarmTaxisFSM_Coherence_entry
		requires SwarmTaxiOpI_platformOps_clone_Turn_4
	}
}

operation clone_normal_SwarmTaxisFSM_i1_t1_op ( ) {
	requires req_normal_SwarmTaxisFSM_i1_t1_op_clocks requires IctrEvars_SwarmTaxisFSM initial i
	final f
	transition t {
		from i
		to f
		action # T
	}
	input context { }
	output context { }
}

operation clone_normal_SwarmTaxisFSM_Forward_entry ( ) {
	//requires req_normal_SwarmTaxisFSM_Forward_entry_softwareOps_clone_normal_SwarmTaxisFSM_Forward_entry 
	requires req_normal_SwarmTaxisFSM_Forward_entry_localVars_3 
	requires I_clone_UpdateAvoidanceRadius_2_softwareOps_clone_normal_SwarmTaxisFSM_Forward_entry 
	requires I_clone_normal_SwarmTaxisFSM_Forward_entry_i_t_op_3_softwareOps_clone_normal_SwarmTaxisFSM_Forward_entry 
	requires I_clone_MoveForward_6_softwareOps_clone_normal_SwarmTaxisFSM_Forward_entry 
	requires IctrEvars_SwarmTaxisFSM initial i
	junction j_3_5
	junction j_2_10
	final f
	transition t {
		from i
		to j_3_5
		action clone_normal_SwarmTaxisFSM_Forward_entry_i_t_op_3 ( )
	}
	transition t_3_5 {
		from j_3_5
		to j_2_10
		action clone_UpdateAvoidanceRadius_2 ( )
	}
	transition t_2_10 {
		from j_2_10
		to f
		action clone_MoveForward_6 ( MoveForwardVal )
	}
	input context { }
	output context { requires SwarmTaxiOpI_platformOps_clone_UpdateAvoidanceRadius_2 }
}

operation clone_normal_SwarmTaxisFSM_Avoidance_entry ( ) {
	//requires req_normal_SwarmTaxisFSM_Avoidance_entry_softwareOps_clone_normal_SwarmTaxisFSM_Avoidance_entry 
	requires SwarmTaxiVarsI_usedVars_SwarmTaxisFSM
	requires I_clone_Turn_5_softwareOps_clone_normal_SwarmTaxisFSM_Avoidance_entry requires IctrEvars_SwarmTaxisFSM initial i
	junction j_2_3
	final f
	transition t {
		from i
		to j_2_3
		action $ CalcAvoidanceHeading ( )
	}
	transition t_2_3 {
		from j_2_3
		to f
		action clone_Turn_5 ( )
	}
	input context { }
	output context { requires req_normal_SwarmTaxisFSM_Avoidance_entry_platformOps_clone_normal_SwarmTaxisFSM_Avoidance_entry }
}

operation clone_UpdateAvoidanceRadius_2 ( ) {
	requires I_clone_normal_UpdateAvoidanceRadius_S_entry_9_softwareOps_clone_UpdateAvoidanceRadius_2 
	requires IctrEvars_SwarmTaxisFSM const avoidanceRadius1 : real
	const avoidanceRadius2 : real
	var illuminated : boolean
	var avoidanceRadius : real
	initial I
	state S {
		initial i
		state EmptyCycle {
		}
		transition tS {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_clone_UpdateAvoidanceRadius_2_S_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( true )
			action exec ; anyRobotToAvoidF = true
		}
		entry clone_normal_UpdateAvoidanceRadius_S_entry_9 ( )
	}
	final F
	transition t1 {
		from I
		to S
	}
	transition t2 {
		from S
		to F
	}
	input context { } 
	output context { requires SwarmTaxiOpI_platformOps_clone_UpdateAvoidanceRadius_2 }
}

operation clone_normal_SwarmTaxisFSM_Forward_entry_i_t_op_3 ( ) {
	requires I_req_normal_SwarmTaxisFSM_Forward_entry_i_t_localVars_6 requires IctrEvars_SwarmTaxisFSM initial i
	final f
	transition t {
		from i
		to f
		action reached = false
	}
	input context { }
	output context { }
}

operation clone_Turn_4 ( ) {
	//requires ITurn_softwareOps_clone_Turn_4 
	requires I_clone_normal_Turn_S_entry_10_softwareOps_clone_Turn_4 requires IctrEvars_SwarmTaxisFSM 
	/* 
	var linearSpeed : real
	var angularSpeed : real
	var reached : boolean
	var desiredTurningDegree : real
	var degreeTurned : real
	var avoidanceRadius : real
	var illuminated : boolean
	*/
	requires SwarmTaxiVarsI_usedVars_SwarmTaxisFSM
	
	const angularSpeed1 : real
	const rotate : real
	
	
	initial I
	state S {
		initial i
		state EmptyCycle {
		}
		transition tS {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_clone_Turn_4_S_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( true )
			action exec ; anyRobotToAvoidF = true
		}
		entry clone_normal_Turn_S_entry_10 ( )
	}
	final F
	transition t1 {
		from I
		to S
	}
	transition t2 {
		from S
		to F
	}
	input context { }
	output context { requires SwarmTaxiOpI_platformOps_clone_Turn_4 }
}

operation clone_Turn_5 ( ) {
	//requires ITurn_softwareOps_clone_Turn_5 
	requires SwarmTaxiVarsI_usedVars_SwarmTaxisFSM
	requires I_clone_normal_Turn_S_entry_8_softwareOps_clone_Turn_5 
	requires IctrEvars_SwarmTaxisFSM 
	
	/* 
	 * var linearSpeed : real
	var angularSpeed : real
	var reached : boolean
	var desiredTurningDegree : real
	var degreeTurned : real
	var avoidanceRadius : real
	var illuminated : boolean
	* *
	*/
	const angularSpeed1 : real
	const rotate : real
	
	
	initial I
	state S {
		initial i
		state EmptyCycle {
		}
		transition tS {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_clone_Turn_5_S_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( true )
			action exec ; anyRobotToAvoidF = true
		}
		entry clone_normal_Turn_S_entry_8 ( )
	}
	final F
	transition t1 {
		from I
		to S
	}
	transition t2 {
		from S
		to F
	}
	input context { }
	output context { requires SwarmTaxiOpI_platformOps_clone_Turn_5 }
}

operation clone_MoveForward_6 ( j : real
) {
	requires I_clone_normal_MoveForward_s1_entry_7_softwareOps_clone_MoveForward_6 
	requires IctrEvars_SwarmTaxisFSM var linearSpeed : real , angularSpeed : real
	initial I
	state s1 {
		initial i
		state EmptyCycle {
		}
		transition ts1 {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_clone_MoveForward_6_s1_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( true )
			action exec ; anyRobotToAvoidF = true
		}
		entry clone_normal_MoveForward_s1_entry_7 ( j )
	}
	final F
	transition t1 {
		from I
		to s1
	}
	transition t2 {
		from s1
		to F
	}
	input context { }
	output context { }
}

operation clone_normal_MoveForward_s1_entry_7 ( j : real
) {
	requires req_normal_MoveForward_s1_entry_localVars_10 
	requires I_clone_normal_MoveForward_s1_entry_j_2_9_t_2_9_op_11_softwareOps_clone_normal_MoveForward_s1_entry_7 
	requires I_clone_normal_MoveForward_s1_entry_i_t_op_21_softwareOps_clone_normal_MoveForward_s1_entry_7 requires IctrEvars_SwarmTaxisFSM initial i
	junction j_2_9
	final f
	transition t {
		from i
		to j_2_9
		action clone_normal_MoveForward_s1_entry_i_t_op_21 ( j )
	}
	transition t_2_9 {
		from j_2_9
		to f
		action clone_normal_MoveForward_s1_entry_j_2_9_t_2_9_op_11 ( )
	}
	input context { }
	output context { }
}

operation clone_normal_Turn_S_entry_8 ( ) {
	//requires req_normal_Turn_S_entry_softwareOps_clone_normal_Turn_S_entry_8 
	requires req_normal_Turn_S_entry_localVars_11 
	requires I_clone_normal_Turn_S_entry_j_2_14_t_2_14_op_12_softwareOps_clone_normal_Turn_S_entry_8 
	requires I_clone_normal_Turn_S_entry_t_3_11_elseJ__t_3_11_elseTA__op_14_softwareOps_clone_normal_Turn_S_entry_8 
	requires I_clone_normal_Turn_S_entry_j_4_7_t_4_7_op_19_softwareOps_clone_normal_Turn_S_entry_8 requires I_clone_normal_Turn_S_entry_t_2_12_elseJ__t_2_12_elseTA__op_20_softwareOps_clone_normal_Turn_S_entry_8 requires I_clone_RotateClockwise_22_softwareOps_clone_normal_Turn_S_entry_8 requires I_clone_RotateAntiClockwise_24_softwareOps_clone_normal_Turn_S_entry_8 requires I_clone_normal_Turn_S_entry_t_3_11_thenJ__t_3_11_thenTA__op_26_softwareOps_clone_normal_Turn_S_entry_8 requires I_clone_normal_Turn_S_entry_j_2_13_t_2_13_op_27_softwareOps_clone_normal_Turn_S_entry_8 requires I_clone_normal_Turn_S_entry_t_2_12_thenJ__t_2_12_thenTA__op_29_softwareOps_clone_normal_Turn_S_entry_8 requires IctrEvars_SwarmTaxisFSM initial i
	junction t_initialJunction_
	junction t_thenJ_
	junction t_elseJ_
	junction j_4_7
	junction j_3_11
	junction t_3_11_elseJ_
	junction t_3_11_thenJ_
	junction j_2_14
	junction j_2_12
	junction t_2_12_elseJ_
	junction t_2_12_thenJ_
	final f
	junction j_2_13
	transition t_initial_ {
		from i
		to t_initialJunction_
	}
	transition t_thenTG_ {
		from t_initialJunction_
		to t_thenJ_
		condition desiredTurningDegree <= 0
	}
	transition t_elseTG_ {
		from t_initialJunction_
		to t_elseJ_
		condition not desiredTurningDegree <= 0
	}
	transition t_thenTA_ {
		from t_thenJ_
		to j_4_7
		action clone_RotateClockwise_22 ( - rotate )
	}
	transition t_elseTA_ {
		from t_elseJ_
		to j_4_7
		action clone_RotateAntiClockwise_24 ( rotate )
	}
	transition t_4_7 {
		from j_4_7
		to j_3_11
		action clone_normal_Turn_S_entry_j_4_7_t_4_7_op_19 ( )
	}
	transition t_3_11_elseTG_ {
		from j_3_11
		to t_3_11_elseJ_
		condition not ( desiredTurningDegree < 0 /\ degreeTurned < desiredTurningDegree )
	}
	transition t_3_11_thenTG_ {
		from j_3_11
		to t_3_11_thenJ_
		condition ( desiredTurningDegree < 0 /\ degreeTurned < desiredTurningDegree )
	}
	transition t_3_11_elseTA_ {
		from t_3_11_elseJ_
		to j_2_12
		action clone_normal_Turn_S_entry_t_3_11_elseJ__t_3_11_elseTA__op_14 ( )
	}
	transition t_3_11_thenTA_ {
		from t_3_11_thenJ_
		to j_2_14
		action clone_normal_Turn_S_entry_t_3_11_thenJ__t_3_11_thenTA__op_26 ( )
	}
	transition t_2_14 {
		from j_2_14
		to j_2_12
		action clone_normal_Turn_S_entry_j_2_14_t_2_14_op_12 ( )
	}
	transition t_2_12_thenTG_ {
		from j_2_12
		to t_2_12_thenJ_
		condition ( desiredTurningDegree > 0 /\ degreeTurned > desiredTurningDegree )
	}
	transition t_2_12_elseTG_ {
		from j_2_12
		to t_2_12_elseJ_
		condition not ( desiredTurningDegree > 0 /\ degreeTurned > desiredTurningDegree )
	}
	transition t_2_12_elseTA_ {
		from t_2_12_elseJ_
		to f
		action clone_normal_Turn_S_entry_t_2_12_elseJ__t_2_12_elseTA__op_20 ( )
	}
	transition t_2_12_thenTA_ {
		from t_2_12_thenJ_
		to j_2_13
		action clone_normal_Turn_S_entry_t_2_12_thenJ__t_2_12_thenTA__op_29 ( )
	}
	transition t_2_13 {
		from j_2_13
		to f
		action clone_normal_Turn_S_entry_j_2_13_t_2_13_op_27 ( )
	}
	input context { }
	output context { }
}

operation clone_normal_UpdateAvoidanceRadius_S_entry_9 ( ) {
	requires req_normal_UpdateAvoidanceRadius_S_entry_localVars_12 requires I_clone_normal_UpdateAvoidanceRadius_S_entry_t_2_8_elseJ__t_2_8_elseTA__op_13_softwareOps_clone_normal_UpdateAvoidanceRadius_S_entry_9 requires I_clone_normal_UpdateAvoidanceRadius_S_entry_t_2_8_thenJ__t_2_8_thenTA__op_28_softwareOps_clone_normal_UpdateAvoidanceRadius_S_entry_9 requires IctrEvars_SwarmTaxisFSM initial i
	junction j_2_8
	junction t_2_8_thenJ_
	junction t_2_8_elseJ_
	final f
	transition t {
		from i
		to j_2_8
		action $ CheckIlluminationStatus ( )
	}
	transition t_2_8_elseTG_ {
		from j_2_8
		to t_2_8_elseJ_
		condition not illuminated == true
	}
	transition t_2_8_thenTG_ {
		from j_2_8
		to t_2_8_thenJ_
		condition illuminated == true
	}
	transition t_2_8_thenTA_ {
		from t_2_8_thenJ_
		to f
		action clone_normal_UpdateAvoidanceRadius_S_entry_t_2_8_thenJ__t_2_8_thenTA__op_28 ( )
	}
	transition t_2_8_elseTA_ {
		from t_2_8_elseJ_
		to f
		action clone_normal_UpdateAvoidanceRadius_S_entry_t_2_8_elseJ__t_2_8_elseTA__op_13 ( )
	}
	input context { }
	output context { requires req_normal_UpdateAvoidanceRadius_S_entry_platformOps_clone_normal_UpdateAvoidanceRadius_S_entry_9 }
}

operation clone_normal_Turn_S_entry_10 ( ) {
	//requires req_normal_Turn_S_entry_softwareOps_clone_normal_Turn_S_entry_10 
	requires req_normal_Turn_S_entry_localVars_13 requires I_clone_normal_Turn_S_entry_j_4_7_t_4_7_op_15_softwareOps_clone_normal_Turn_S_entry_10 requires I_clone_RotateAntiClockwise_16_softwareOps_clone_normal_Turn_S_entry_10 requires I_clone_RotateClockwise_17_softwareOps_clone_normal_Turn_S_entry_10 requires I_clone_normal_Turn_S_entry_t_2_12_thenJ__t_2_12_thenTA__op_18_softwareOps_clone_normal_Turn_S_entry_10 requires I_clone_normal_Turn_S_entry_j_2_14_t_2_14_op_23_softwareOps_clone_normal_Turn_S_entry_10 requires I_clone_normal_Turn_S_entry_j_2_13_t_2_13_op_25_softwareOps_clone_normal_Turn_S_entry_10 requires I_clone_normal_Turn_S_entry_t_2_12_elseJ__t_2_12_elseTA__op_30_softwareOps_clone_normal_Turn_S_entry_10 requires I_clone_normal_Turn_S_entry_t_3_11_elseJ__t_3_11_elseTA__op_31_softwareOps_clone_normal_Turn_S_entry_10 requires I_clone_normal_Turn_S_entry_t_3_11_thenJ__t_3_11_thenTA__op_32_softwareOps_clone_normal_Turn_S_entry_10 requires IctrEvars_SwarmTaxisFSM initial i
	junction t_initialJunction_
	junction t_elseJ_
	junction t_thenJ_
	junction j_4_7
	junction j_3_11
	junction t_3_11_elseJ_
	junction t_3_11_thenJ_
	junction j_2_12
	junction j_2_14
	junction t_2_12_elseJ_
	junction t_2_12_thenJ_
	junction j_2_13
	final f
	transition t_initial_ {
		from i
		to t_initialJunction_
	}
	transition t_elseTG_ {
		from t_initialJunction_
		to t_elseJ_
		condition not desiredTurningDegree <= 0
	}
	transition t_thenTG_ {
		from t_initialJunction_
		to t_thenJ_
		condition desiredTurningDegree <= 0
	}
	transition t_elseTA_ {
		from t_elseJ_
		to j_4_7
		action clone_RotateAntiClockwise_16 ( rotate )
	}
	transition t_thenTA_ {
		from t_thenJ_
		to j_4_7
		action clone_RotateClockwise_17 ( - rotate )
	}
	transition t_4_7 {
		from j_4_7
		to j_3_11
		action clone_normal_Turn_S_entry_j_4_7_t_4_7_op_15 ( )
	}
	transition t_3_11_elseTG_ {
		from j_3_11
		to t_3_11_elseJ_
		condition not ( desiredTurningDegree < 0 /\ degreeTurned < desiredTurningDegree )
	}
	transition t_3_11_thenTG_ {
		from j_3_11
		to t_3_11_thenJ_
		condition ( desiredTurningDegree < 0 /\ degreeTurned < desiredTurningDegree )
	}
	transition t_3_11_elseTA_ {
		from t_3_11_elseJ_
		to j_2_12
		action clone_normal_Turn_S_entry_t_3_11_elseJ__t_3_11_elseTA__op_31 ( )
	}
	transition t_3_11_thenTA_ {
		from t_3_11_thenJ_
		to j_2_14
		action clone_normal_Turn_S_entry_t_3_11_thenJ__t_3_11_thenTA__op_32 ( )
	}
	transition t_2_12_thenTG_ {
		from j_2_12
		to t_2_12_thenJ_
		condition ( desiredTurningDegree > 0 /\ degreeTurned > desiredTurningDegree )
	}
	transition t_2_12_elseTG_ {
		from j_2_12
		to t_2_12_elseJ_
		condition not ( desiredTurningDegree > 0 /\ degreeTurned > desiredTurningDegree )
	}
	transition t_2_14 {
		from j_2_14
		to j_2_12
		action clone_normal_Turn_S_entry_j_2_14_t_2_14_op_23 ( )
	}
	transition t_2_12_elseTA_ {
		from t_2_12_elseJ_
		to f
		action clone_normal_Turn_S_entry_t_2_12_elseJ__t_2_12_elseTA__op_30 ( )
	}
	transition t_2_12_thenTA_ {
		from t_2_12_thenJ_
		to j_2_13
		action clone_normal_Turn_S_entry_t_2_12_thenJ__t_2_12_thenTA__op_18 ( )
	}
	transition t_2_13 {
		from j_2_13
		to f
		action clone_normal_Turn_S_entry_j_2_13_t_2_13_op_25 ( )
	}
	input context { }
	output context { }
}

operation clone_normal_MoveForward_s1_entry_j_2_9_t_2_9_op_11 ( ) {
	requires I_req_normal_MoveForward_s1_entry_j_2_9_t_2_9_localVars_14 requires IctrEvars_SwarmTaxisFSM initial i
	final f
	transition t {
		from i
		to f
		action angularSpeed = 0
	}
	input context { }
	output context { }
}

operation clone_normal_Turn_S_entry_j_2_14_t_2_14_op_12 ( ) {
	requires I_req_normal_Turn_S_entry_j_2_14_t_2_14_localVars_15 requires IctrEvars_SwarmTaxisFSM initial i
	final f
	transition t {
		from i
		to f
		action degreeTurned = 0
	}
	input context { }
	output context { }
}

operation clone_normal_UpdateAvoidanceRadius_S_entry_t_2_8_elseJ__t_2_8_elseTA__op_13 ( ) {
	requires I_req_normal_UpdateAvoidanceRadius_S_entry_t_2_8_elseJ__t_2_8_elseTA__localVars_16 requires IctrEvars_SwarmTaxisFSM initial i
	final f
	transition t {
		from i
		to f
		action avoidanceRadius = avoidanceRadius1
	}
	input context { }
	output context { }
}

operation clone_normal_Turn_S_entry_t_3_11_elseJ__t_3_11_elseTA__op_14 ( ) {
	requires IctrEvars_SwarmTaxisFSM initial i
	final f
	transition t {
		from i
		to f
		action skip
	}
	input context { }
	output context { }
}

operation clone_normal_Turn_S_entry_j_4_7_t_4_7_op_15 ( ) {
	requires I_req_normal_Turn_S_entry_j_4_7_t_4_7_localVars_18 requires IctrEvars_SwarmTaxisFSM initial i
	final f
	transition t {
		from i
		to f
		action degreeTurned = degreeTurned + angularSpeed * angularSpeed1
	}
	input context { }
	output context { }
}

operation clone_RotateAntiClockwise_16 ( j : real
) {
	requires SwarmTaxiVarsI_localVars_19 requires I_clone_normal_RotateAntiClockwise_s1_entry_35_softwareOps_clone_RotateAntiClockwise_16 requires IctrEvars_SwarmTaxisFSM initial I
	state s1 {
		initial i
		state EmptyCycle {
		}
		transition ts1 {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_clone_RotateAntiClockwise_16_s1_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( true )
			action exec ; anyRobotToAvoidF = true
		}
		entry clone_normal_RotateAntiClockwise_s1_entry_35 ( j )
	}
	final F
	transition t1 {
		from I
		to s1
	}
	transition t2 {
		from s1
		to F
	}
	input context { }
	output context { }
}

operation clone_RotateClockwise_17 ( j : real
) {
	requires I_clone_normal_RotateClockwise_s1_entry_36_softwareOps_clone_RotateClockwise_17 requires IctrEvars_SwarmTaxisFSM var linearSpeed : real , angularSpeed : real
	initial I
	state s1 {
		initial i
		state EmptyCycle {
		}
		transition ts1 {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_clone_RotateClockwise_17_s1_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( true )
			action exec ; anyRobotToAvoidF = true
		}
		entry clone_normal_RotateClockwise_s1_entry_36 ( j )
	}
	final F
	transition t1 {
		from I
		to s1
	}
	transition t2 {
		from s1
		to F
	}
	input context { }
	output context { }
}

operation clone_normal_Turn_S_entry_t_2_12_thenJ__t_2_12_thenTA__op_18 ( ) {
	requires I_req_normal_Turn_S_entry_t_2_12_thenJ__t_2_12_thenTA__localVars_21 requires IctrEvars_SwarmTaxisFSM initial i
	final f
	transition t {
		from i
		to f
		action reached = true
	}
	input context { }
	output context { }
}

operation clone_normal_Turn_S_entry_j_4_7_t_4_7_op_19 ( ) {
	requires I_req_normal_Turn_S_entry_j_4_7_t_4_7_localVars_22 requires IctrEvars_SwarmTaxisFSM initial i
	final f
	transition t {
		from i
		to f
		action degreeTurned = degreeTurned + angularSpeed * angularSpeed1
	}
	input context { }
	output context { }
}

operation clone_normal_Turn_S_entry_t_2_12_elseJ__t_2_12_elseTA__op_20 ( ) {
	requires IctrEvars_SwarmTaxisFSM initial i
	final f
	transition t {
		from i
		to f
		action skip
	}
	input context { }
	output context { }
}

operation clone_normal_MoveForward_s1_entry_i_t_op_21 ( j : real
) {
	requires I_req_normal_MoveForward_s1_entry_i_t_localVars_24 requires IctrEvars_SwarmTaxisFSM initial i
	final f
	transition t {
		from i
		to f
		action linearSpeed = j
	}
	input context { }
	output context { }
}

operation clone_RotateClockwise_22 ( j : real
) {
	requires I_clone_normal_RotateClockwise_s1_entry_33_softwareOps_clone_RotateClockwise_22 requires IctrEvars_SwarmTaxisFSM var linearSpeed : real , angularSpeed : real
	initial I
	state s1 {
		initial i
		state EmptyCycle {
		}
		transition ts1 {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_clone_RotateClockwise_22_s1_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( true )
			action exec ; anyRobotToAvoidF = true
		}
		entry clone_normal_RotateClockwise_s1_entry_33 ( j )
	}
	final F
	transition t1 {
		from I
		to s1
	}
	transition t2 {
		from s1
		to F
	}
	input context { }
	output context { }
}

operation clone_normal_Turn_S_entry_j_2_14_t_2_14_op_23 ( ) {
	requires I_req_normal_Turn_S_entry_j_2_14_t_2_14_localVars_26 requires IctrEvars_SwarmTaxisFSM initial i
	final f
	transition t {
		from i
		to f
		action degreeTurned = 0
	}
	input context { }
	output context { }
}

operation clone_RotateAntiClockwise_24 ( j : real
) {
	requires SwarmTaxiVarsI_localVars_27 requires I_clone_normal_RotateAntiClockwise_s1_entry_34_softwareOps_clone_RotateAntiClockwise_24 requires IctrEvars_SwarmTaxisFSM initial I
	state s1 {
		initial i
		state EmptyCycle {
		}
		transition ts1 {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_clone_RotateAntiClockwise_24_s1_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( true )
			action exec ; anyRobotToAvoidF = true
		}
		entry clone_normal_RotateAntiClockwise_s1_entry_34 ( j )
	}
	final F
	transition t1 {
		from I
		to s1
	}
	transition t2 {
		from s1
		to F
	}
	input context { }
	output context { }
}

operation clone_normal_Turn_S_entry_j_2_13_t_2_13_op_25 ( ) {
	requires I_req_normal_Turn_S_entry_j_2_13_t_2_13_localVars_28 requires IctrEvars_SwarmTaxisFSM initial i
	final f
	transition t {
		from i
		to f
		action degreeTurned = 0
	}
	input context { }
	output context { }
}

operation clone_normal_Turn_S_entry_t_3_11_thenJ__t_3_11_thenTA__op_26 ( ) {
	requires I_req_normal_Turn_S_entry_t_3_11_thenJ__t_3_11_thenTA__localVars_29 requires IctrEvars_SwarmTaxisFSM initial i
	final f
	transition t {
		from i
		to f
		action reached = true
	}
	input context { }
	output context { }
}

operation clone_normal_Turn_S_entry_j_2_13_t_2_13_op_27 ( ) {
	requires I_req_normal_Turn_S_entry_j_2_13_t_2_13_localVars_30 requires IctrEvars_SwarmTaxisFSM initial i
	final f
	transition t {
		from i
		to f
		action degreeTurned = 0
	}
	input context { }
	output context { }
}

operation clone_normal_UpdateAvoidanceRadius_S_entry_t_2_8_thenJ__t_2_8_thenTA__op_28 ( ) {
	requires I_req_normal_UpdateAvoidanceRadius_S_entry_t_2_8_thenJ__t_2_8_thenTA__localVars_31 requires IctrEvars_SwarmTaxisFSM initial i
	final f
	transition t {
		from i
		to f
		action avoidanceRadius = avoidanceRadius2
	}
	input context { }
	output context { }
}

operation clone_normal_Turn_S_entry_t_2_12_thenJ__t_2_12_thenTA__op_29 ( ) {
	requires I_req_normal_Turn_S_entry_t_2_12_thenJ__t_2_12_thenTA__localVars_32 requires IctrEvars_SwarmTaxisFSM initial i
	final f
	transition t {
		from i
		to f
		action reached = true
	}
	input context { }
	output context { }
}

operation clone_normal_Turn_S_entry_t_2_12_elseJ__t_2_12_elseTA__op_30 ( ) {
	requires IctrEvars_SwarmTaxisFSM initial i
	final f
	transition t {
		from i
		to f
		action skip
	}
	input context { }
	output context { }
}

operation clone_normal_Turn_S_entry_t_3_11_elseJ__t_3_11_elseTA__op_31 ( ) {
	requires IctrEvars_SwarmTaxisFSM initial i
	final f
	transition t {
		from i
		to f
		action skip
	}
	input context { }
	output context { }
}

operation clone_normal_Turn_S_entry_t_3_11_thenJ__t_3_11_thenTA__op_32 ( ) {
	requires I_req_normal_Turn_S_entry_t_3_11_thenJ__t_3_11_thenTA__localVars_35 requires IctrEvars_SwarmTaxisFSM initial i
	final f
	transition t {
		from i
		to f
		action reached = true
	}
	input context { }
	output context { }
}

operation clone_normal_RotateClockwise_s1_entry_33 ( j : real
) {
	requires req_normal_RotateClockwise_s1_entry_localVars_36 requires I_clone_normal_RotateClockwise_s1_entry_i_t_op_38_softwareOps_clone_normal_RotateClockwise_s1_entry_33 requires I_clone_normal_RotateClockwise_s1_entry_j_2_2_t_2_2_op_40_softwareOps_clone_normal_RotateClockwise_s1_entry_33 requires IctrEvars_SwarmTaxisFSM initial i
	junction j_2_2
	final f
	transition t {
		from i
		to j_2_2
		action clone_normal_RotateClockwise_s1_entry_i_t_op_38 ( )
	}
	transition t_2_2 {
		from j_2_2
		to f
		action clone_normal_RotateClockwise_s1_entry_j_2_2_t_2_2_op_40 ( j )
	}
	input context { }
	output context { }
}

operation clone_normal_RotateAntiClockwise_s1_entry_34 ( j : real
) {
	requires req_normal_RotateAntiClockwise_s1_entry_localVars_37 requires I_clone_normal_RotateAntiClockwise_s1_entry_i_t_op_39_softwareOps_clone_normal_RotateAntiClockwise_s1_entry_34 requires I_clone_normal_RotateAntiClockwise_s1_entry_j_2_6_t_2_6_op_42_softwareOps_clone_normal_RotateAntiClockwise_s1_entry_34 requires IctrEvars_SwarmTaxisFSM initial i
	junction j_2_6
	final f
	transition t {
		from i
		to j_2_6
		action clone_normal_RotateAntiClockwise_s1_entry_i_t_op_39 ( )
	}
	transition t_2_6 {
		from j_2_6
		to f
		action clone_normal_RotateAntiClockwise_s1_entry_j_2_6_t_2_6_op_42 ( j )
	}
	input context { }
	output context { }
}

operation clone_normal_RotateAntiClockwise_s1_entry_35 ( j : real
) {
	requires req_normal_RotateAntiClockwise_s1_entry_localVars_38 requires I_clone_normal_RotateAntiClockwise_s1_entry_i_t_op_43_softwareOps_clone_normal_RotateAntiClockwise_s1_entry_35 requires I_clone_normal_RotateAntiClockwise_s1_entry_j_2_6_t_2_6_op_44_softwareOps_clone_normal_RotateAntiClockwise_s1_entry_35 requires IctrEvars_SwarmTaxisFSM initial i
	junction j_2_6
	final f
	transition t {
		from i
		to j_2_6
		action clone_normal_RotateAntiClockwise_s1_entry_i_t_op_43 ( )
	}
	transition t_2_6 {
		from j_2_6
		to f
		action clone_normal_RotateAntiClockwise_s1_entry_j_2_6_t_2_6_op_44 ( j )
	}
	input context { }
	output context { }
}

operation clone_normal_RotateClockwise_s1_entry_36 ( j : real
) {
	requires req_normal_RotateClockwise_s1_entry_localVars_39 requires I_clone_normal_RotateClockwise_s1_entry_i_t_op_37_softwareOps_clone_normal_RotateClockwise_s1_entry_36 requires I_clone_normal_RotateClockwise_s1_entry_j_2_2_t_2_2_op_41_softwareOps_clone_normal_RotateClockwise_s1_entry_36 requires IctrEvars_SwarmTaxisFSM initial i
	junction j_2_2
	final f
	transition t {
		from i
		to j_2_2
		action clone_normal_RotateClockwise_s1_entry_i_t_op_37 ( )
	}
	transition t_2_2 {
		from j_2_2
		to f
		action clone_normal_RotateClockwise_s1_entry_j_2_2_t_2_2_op_41 ( j )
	}
	input context { }
	output context { }
}

operation clone_normal_RotateClockwise_s1_entry_i_t_op_37 ( ) {
	requires I_req_normal_RotateClockwise_s1_entry_i_t_localVars_40 requires IctrEvars_SwarmTaxisFSM initial i
	final f
	transition t {
		from i
		to f
		action linearSpeed = 0
	}
	input context { }
	output context { }
}

operation clone_normal_RotateClockwise_s1_entry_i_t_op_38 ( ) {
	requires I_req_normal_RotateClockwise_s1_entry_i_t_localVars_41 requires IctrEvars_SwarmTaxisFSM initial i
	final f
	transition t {
		from i
		to f
		action linearSpeed = 0
	}
	input context { }
	output context { }
}

operation clone_normal_RotateAntiClockwise_s1_entry_i_t_op_39 ( ) {
	requires I_req_normal_RotateAntiClockwise_s1_entry_i_t_localVars_42 requires IctrEvars_SwarmTaxisFSM initial i
	final f
	transition t {
		from i
		to f
		action linearSpeed = 0
	}
	input context { }
	output context { }
}

operation clone_normal_RotateClockwise_s1_entry_j_2_2_t_2_2_op_40 ( j : real
) {
	requires I_req_normal_RotateClockwise_s1_entry_j_2_2_t_2_2_localVars_43 requires IctrEvars_SwarmTaxisFSM initial i
	final f
	transition t {
		from i
		to f
		action angularSpeed = j
	}
	input context { }
	output context { }
}

operation clone_normal_RotateClockwise_s1_entry_j_2_2_t_2_2_op_41 ( j : real
) {
	requires I_req_normal_RotateClockwise_s1_entry_j_2_2_t_2_2_localVars_44 requires IctrEvars_SwarmTaxisFSM initial i
	final f
	transition t {
		from i
		to f
		action angularSpeed = j
	}
	input context { }
	output context { }
}

operation clone_normal_RotateAntiClockwise_s1_entry_j_2_6_t_2_6_op_42 ( j : real
) {
	requires I_req_normal_RotateAntiClockwise_s1_entry_j_2_6_t_2_6_localVars_45 requires IctrEvars_SwarmTaxisFSM initial i
	final f
	transition t {
		from i
		to f
		action angularSpeed = j
	}
	input context { }
	output context { }
}

operation clone_normal_RotateAntiClockwise_s1_entry_i_t_op_43 ( ) {
	requires I_req_normal_RotateAntiClockwise_s1_entry_i_t_localVars_46 requires IctrEvars_SwarmTaxisFSM initial i
	final f
	transition t {
		from i
		to f
		action linearSpeed = 0
	}
	input context { }
	output context { }
}

operation clone_normal_RotateAntiClockwise_s1_entry_j_2_6_t_2_6_op_44 ( j : real
) {
	requires I_req_normal_RotateAntiClockwise_s1_entry_j_2_6_t_2_6_localVars_47 requires IctrEvars_SwarmTaxisFSM initial i
	final f
	transition t {
		from i
		to f
		action angularSpeed = j
	}
	input context { }
	output context { }
}

module ModTaxi {
	robotic platform robotTaxi {
		provides SwarmTaxiOpI 
		uses SwarmTaxiEventsI_inpEvs_SwarmTaxisFSM
		}

	cref ctrl1 = ctrlTaxi
	connection robotTaxi on anyRobotToAvoid to ctrl1 on anyRobotToAvoid ( _async )
	cycleDef cycle == 1
}

