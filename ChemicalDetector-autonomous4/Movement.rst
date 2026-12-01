package pre_pkg__sim import pre_pkg_main_sim::*
 interface req_normal_Movement_Found_entry_platformOps_clone_normal_Movement_Found_entry {
	move ( lv : real , a : Angle )
}

interface I_events_normal_Movement_Found_entry_outEvs_5 {
	event flag
}

interface I_clone_normal_Movement_Found_entry_j_2_2_t_2_2_op_8_softwareOps_clone_normal_Movement_Found_entry {
	clone_normal_Movement_Found_entry_j_2_2_t_2_2_op_8 ( )
}

interface I_clone_waitOp_7_softwareOps_clone_normal_Movement_Avoiding_entry {
	clone_waitOp_7 ( i : nat )
}

interface I_clone_normal_Movement_Avoiding_entry_i_t_op_12_softwareOps_clone_normal_Movement_Avoiding_entry {
	clone_normal_Movement_Avoiding_entry_i_t_op_12 ( )
}

interface I_clone_normal_Movement_Avoiding_entry_j_3_3_t_3_3_op_11_softwareOps_clone_normal_Movement_Avoiding_entry {
	clone_normal_Movement_Avoiding_entry_j_3_3_t_3_3_op_11 ( )
}

interface IctrEvars_Movement {
	var stopF : boolean = true , resumeF : boolean = true , obstacleF : boolean = true , turnF : boolean = true , odometerF : boolean = true
}

interface I_events_normal_Movement_Avoiding_entry_inpEvs_6 {
	event odometer : real
}

interface req_normal_Movement_Avoiding_entry_localVars_6 {
	var d0 : real
	const evadeTime : nat
}

interface I_clone_waitOp_6_softwareOps_clone_normal_Movement_TryingAgain_t10_op {
	clone_waitOp_6 ( i : nat )
}

interface I_clone_waitOp_9_softwareOps_clone_normal_Movement_GettingOut_entry {
	clone_waitOp_9 ( i : nat )
}

interface req_normal_Movement_GettingOut_entry_platformOps_clone_normal_Movement_GettingOut_entry {
	shortRandomWalk ( )
}

interface I_clone_waitOp_10_softwareOps_clone_normal_Movement_Waiting_entry {
	clone_waitOp_10 ( i : nat )
}

interface I_events_normal_Movement_TryingAgain_t11_op_inpEvs_10 {
	event odometer : real
}

interface req_normal_Movement_TryingAgain_t11_op_localVars_10 {
	var d1 : real
}

interface I_events_normal_Movement_Found_entry_j_2_2_t_2_2_outEvs_13 {
	event flag
}

interface I_events_normal_Movement_Avoiding_entry_i_t_inpEvs_17 {
	event odometer : real
}

interface I_req_normal_Movement_Avoiding_entry_i_t_localVars_17 {
	var d0 : real
}

interface I_clone_normal_Movement_GettingOut_entry_softwareOps_Movement {
	clone_normal_Movement_GettingOut_entry ( )
}

interface I_clone_normal_Movement_Avoiding_entry_softwareOps_Movement {
	clone_normal_Movement_Avoiding_entry ( )
}

interface I_clone_normal_Movement_Waiting_entry_softwareOps_Movement {
	clone_normal_Movement_Waiting_entry ( )
}

interface I_clone_normal_Movement_TryingAgain_t11_op_softwareOps_Movement {
	clone_normal_Movement_TryingAgain_t11_op ( )
}

interface I_clone_normal_Movement_Found_entry_softwareOps_Movement {
	clone_normal_Movement_Found_entry ( )
}

interface I_clone_normal_Movement_TryingAgain_t10_op_softwareOps_Movement {
	clone_normal_Movement_TryingAgain_t10_op ( )
}

interface Operations_platformOps_Movement {
	move ( lv : real , a : Angle )
	randomWalk ( )
	shortRandomWalk ( )
}

interface I_inpEvs_Movement {
	event obstacle : Loc
	event odometer : real
	event resume
	event turn : Angle
	event stop
}

stm Movement {
	uses IctrEvars_Movement requires I_clone_normal_Movement_Found_entry_softwareOps_Movement requires I_clone_normal_Movement_Avoiding_entry_softwareOps_Movement requires I_clone_normal_Movement_TryingAgain_t10_op_softwareOps_Movement requires I_clone_normal_Movement_GettingOut_entry_softwareOps_Movement requires I_clone_normal_Movement_Waiting_entry_softwareOps_Movement requires I_clone_normal_Movement_TryingAgain_t11_op_softwareOps_Movement 
	const lv : real , evadeTime : nat , stuckPeriod : nat , stuckDist : real 
	//, outPeriod : nat = 1
	var a : Angle , d0 : real , d1 : real
	var l : Loc
	clock T
	input context { uses I_inpEvs_Movement }
	output context { requires Operations_platformOps_Movement event flag }
	cycleDef cycle == 1
	initial i1
	state Waiting {
		initial i
		state EmptyCycle {
		}
		transition tWaiting {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle{
			from EmptyCycle
			to EmptyCycle
			condition not 
			( (true /\ $turn  /\ turnF) \/ (true /\ $stop /\ stopF) \/ (true /\ $resume /\ resumeF) )
			action exec ; ( odometerF = true ; ( turnF = true ; ( obstacleF = true ; ( resumeF = true ; stopF = true ) ) ) )
		}
		entry clone_normal_Movement_Waiting_entry ( )
		during $ randomWalk ( )
	}
	state Found {
		initial i
		state EmptyCycle {
		}
		transition tFound {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_Movement_Found_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( true )
			action exec ; ( odometerF = true ; ( turnF = true ; ( obstacleF = true ; ( resumeF = true ; stopF = true ) ) ) )
		}
		entry clone_normal_Movement_Found_entry ( )
	}
	state Going {
		initial i
		state EmptyCycle {
		}
		transition tGoing {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_Movement_Going_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( ( ( true /\ ( ( $ stop /\ stopF ) ) ) \/ ( true /\ ( ( $ turn  /\ turnF ) ) ) ) \/ ( true /\ ( ( $ obstacle /\ obstacleF ) ) ) )
			action exec ; ( odometerF = true ; ( turnF = true ; ( obstacleF = true ; ( resumeF = true ; stopF = true ) ) ) )
		}
		entry $ move ( 1 , a )
	}
	state Avoiding {
		initial i
		state EmptyCycle {
		}
		transition tAvoiding {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_Movement_Avoiding_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( ( ( ( true /\ ( ( $ stop /\ stopF ) ) ) \/ ( true /\ ( ( $ resume /\ resumeF ) ) ) ) \/ ( true /\ ( ( $ resume /\ resumeF ) ) ) ) \/ ( true /\ ( ( $ turn  /\ turnF ) ) ) )
			action exec ; ( odometerF = true ; ( turnF = true ; ( obstacleF = true ; ( resumeF = true ; stopF = true ) ) ) )
		}
		entry clone_normal_Movement_Avoiding_entry ( )
	}
	final j1
	state TryingAgain {
		initial i
		state EmptyCycle {
		}
		transition tTryingAgain {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_Movement_TryingAgain_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( ( ( ( true /\ ( ( $ stop /\ stopF ) ) ) \/ ( true /\ ( ( $ resume /\ resumeF ) ) ) ) \/ ( true /\ ( ( $ turn  /\ turnF ) ) ) ) \/ ( true /\ ( ( $ obstacle  /\ obstacleF ) ) ) )
			action exec ; ( odometerF = true ; ( turnF = true ; ( obstacleF = true ; ( resumeF = true ; stopF = true ) ) ) )
		}
		entry $ move ( 2 , a )
	}
	state AvoidingAgain {
		initial i
		state EmptyCycle {
		}
		transition tAvoidingAgain {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_Movement_AvoidingAgain_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( ( ( ( true /\ ( ( $ stop /\ stopF ) ) ) \/ ( since ( T ) < stuckPeriod \/ d1 - d0 > stuckDist ) ) \/ ( since ( T ) >= stuckPeriod /\ d1 - d0 <= stuckDist ) ) \/ ( true /\ ( ( $ resume /\ resumeF ) ) ) )
			action exec ; ( odometerF = true ; ( turnF = true ; ( obstacleF = true ; ( resumeF = true ; stopF = true ) ) ) )
		}
	}
	state GettingOut {
		initial i
		state EmptyCycle {
		}
		transition tGettingOut {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_Movement_GettingOut_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( ( ( true /\ ( ( $ turn  /\ turnF ) ) ) \/ ( true /\ ( ( $ stop /\ stopF ) ) ) ) \/ ( true /\ ( ( $ resume /\ resumeF ) ) ) )
			action exec ; ( odometerF = true ; ( turnF = true ; ( obstacleF = true ; ( resumeF = true ; stopF = true ) ) ) )
		}
		entry clone_normal_Movement_GettingOut_entry ( )
	}
	transition t1 {
		from i1
		to Waiting
	}
	transition t2 {
		from Waiting
		to Going
		condition ( $ turn ? a /\ turnF )
		action turnF = false
	}
	transition t15 {
		from Waiting
		to Found
		condition ( $ stop /\ stopF )
		action stopF = false
	}
	transition t0 {
		from Waiting
		to Waiting
		condition ( $ resume /\ resumeF )
		action resumeF = false
	}
	transition t5 {
		from Found
		to j1
	}
	transition t4 {
		from Going
		to Found
		condition ( $ stop /\ stopF )
		action stopF = false
	}
	transition t3 {
		from Going
		to Going
		condition ( $ turn ? a /\ turnF )
		action turnF = false
	}
	transition t6 {
		from Going
		to Avoiding
		# T
		condition ( $ obstacle ? l /\ obstacleF )
		action obstacleF = false
	}
	transition t18 {
		from Avoiding
		to Found
		condition ( $ stop /\ stopF )
		action stopF = false
	}
	transition t21 {
		from Avoiding
		to Going
		condition ( $ resume /\ resumeF )
		action resumeF = false
	}
	transition t19 {
		from Avoiding
		to Waiting
		condition ( $ resume /\ resumeF )
		action resumeF = false
	}
	transition t7 {
		from Avoiding
		to TryingAgain
		condition ( $ turn ? a /\ turnF )
		action turnF = false
	}
	transition t9 {
		from TryingAgain
		to Found
		condition ( $ stop /\ stopF )
		action stopF = false
	}
	transition t10 {
		from TryingAgain
		to Waiting
		condition ( $ resume /\ resumeF )
		action clone_normal_Movement_TryingAgain_t10_op ( ); resumeF = false
	}
	transition t8 {
		from TryingAgain
		to TryingAgain
		condition ( $ turn ? a /\ turnF )
		action turnF = false
	}
	transition t11 {
		from TryingAgain
		to AvoidingAgain
		condition ( $ obstacle ? l /\ obstacleF )
		action clone_normal_Movement_TryingAgain_t11_op ( ); obstacleF = false
	}
	transition t17 {
		from AvoidingAgain
		to Found
		condition ( $ stop /\ stopF )
		action stopF = false
	}
	transition t12 {
		from AvoidingAgain
		to Avoiding
		# T
		condition since ( T ) < stuckPeriod \/ d1 - d0 > stuckDist
	}
	transition t13 {
		from AvoidingAgain
		to GettingOut
		condition since ( T ) >= stuckPeriod /\ d1 - d0 <= stuckDist
	}
	transition t22 {
		from AvoidingAgain
		to Waiting
		condition ( $ resume /\ resumeF )
		action resumeF = false
	}
	transition t14 {
		from GettingOut
		to Going
		condition ( $ turn ? a /\ turnF )
		action turnF = false
	}
	transition t16 {
		from GettingOut
		to Found
		condition ( $ stop /\ stopF )
		action stopF = false
	}
	transition t20 {
		from GettingOut
		to Waiting
		condition ( $ resume /\ resumeF )
		action resumeF = false
	}
}

operation clone_normal_Movement_Found_entry ( ) {
	requires I_clone_normal_Movement_Found_entry_j_2_2_t_2_2_op_8_softwareOps_clone_normal_Movement_Found_entry requires IctrEvars_Movement initial i
	junction j_2_2
	final f
	transition t {
		from i
		to j_2_2
		action $ move ( 0 , Angle :: Front )
	}
	transition t_2_2 {
		from j_2_2
		to f
		action clone_normal_Movement_Found_entry_j_2_2_t_2_2_op_8 ( )
	}
	input context { }
	output context { uses I_events_normal_Movement_Found_entry_outEvs_5 requires req_normal_Movement_Found_entry_platformOps_clone_normal_Movement_Found_entry }
}

operation clone_normal_Movement_Avoiding_entry ( ) {
	requires req_normal_Movement_Avoiding_entry_localVars_6 requires I_clone_waitOp_7_softwareOps_clone_normal_Movement_Avoiding_entry requires I_clone_normal_Movement_Avoiding_entry_j_3_3_t_3_3_op_11_softwareOps_clone_normal_Movement_Avoiding_entry requires I_clone_normal_Movement_Avoiding_entry_i_t_op_12_softwareOps_clone_normal_Movement_Avoiding_entry requires IctrEvars_Movement initial i
	junction j_3_3
	junction j_2_5
	final f
	transition t {
		from i
		to j_3_3
		action clone_normal_Movement_Avoiding_entry_i_t_op_12 ( )
	}
	transition t_3_3 {
		from j_3_3
		to j_2_5
		action clone_normal_Movement_Avoiding_entry_j_3_3_t_3_3_op_11 ( )
	}
	transition t_2_5 {
		from j_2_5
		to f
		action clone_waitOp_7 ( evadeTime )
	}
	input context { uses I_events_normal_Movement_Avoiding_entry_inpEvs_6 }
	output context { }
}

operation clone_normal_Movement_TryingAgain_t10_op ( ) {
	requires I_clone_waitOp_6_softwareOps_clone_normal_Movement_TryingAgain_t10_op requires IctrEvars_Movement initial i
	final f
	transition t {
		from i
		to f
		action clone_waitOp_6 ( 1 )
	}
	input context { }
	output context { }
}

operation clone_normal_Movement_GettingOut_entry ( ) {
	requires I_clone_waitOp_9_softwareOps_clone_normal_Movement_GettingOut_entry requires IctrEvars_Movement initial i
	junction j_2_4
	final f
	transition t {
		from i
		to j_2_4
		action $ shortRandomWalk ( )
	}
	transition t_2_4 {
		from j_2_4
		to f
		action clone_waitOp_9 ( 1 )
	}
	input context { }
	output context { requires req_normal_Movement_GettingOut_entry_platformOps_clone_normal_Movement_GettingOut_entry }
}

operation clone_normal_Movement_Waiting_entry ( ) {
	requires I_clone_waitOp_10_softwareOps_clone_normal_Movement_Waiting_entry requires IctrEvars_Movement initial i
	final f
	transition t {
		from i
		to f
		action clone_waitOp_10 ( 1 )
	}
	input context { }
	output context { }
}

operation clone_normal_Movement_TryingAgain_t11_op ( ) {
	requires req_normal_Movement_TryingAgain_t11_op_localVars_10 requires IctrEvars_Movement initial i
	junction j
	final f
	transition tr1 {
		from i
		to j
	}
	transition tr2 {
		from j
		to j
		condition not ( $ odometer /\ odometerF )
		action exec ; ( odometerF = true ; ( turnF = true ; ( obstacleF = true ; ( resumeF = true ; stopF = true ) ) ) )
	}
	transition tr3 {
		from j
		to f
		condition ( $ odometer ? d1 /\ odometerF )
		action odometerF = false
	}
	input context { uses I_events_normal_Movement_TryingAgain_t11_op_inpEvs_10 }
	output context { }
}

operation clone_waitOp_6 ( i : nat
) {
	requires IctrEvars_Movement initial i0
	state Waiting {
		initial i
		state EmptyCycle {
		}
		transition t {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_clone_waitOp_6_Waiting_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( since ( C ) == i )
			action exec ; ( odometerF = true ; ( turnF = true ; ( obstacleF = true ; ( resumeF = true ; stopF = true ) ) ) )
		}
	}
	final f
	transition t {
		from i0
		to Waiting
		action # C
	}
	transition t2 {
		from Waiting
		to f
		condition since ( C ) == i
	}
	clock C
	input context { }
	output context { }
}

operation clone_waitOp_7 ( i : nat
) {
	requires IctrEvars_Movement initial i0
	state Waiting {
		initial i
		state EmptyCycle {
		}
		transition t {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_clone_waitOp_7_Waiting_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( since ( C ) == i )
			action exec ; ( odometerF = true ; ( turnF = true ; ( obstacleF = true ; ( resumeF = true ; stopF = true ) ) ) )
		}
	}
	final f
	transition t {
		from i0
		to Waiting
		action # C
	}
	transition t2 {
		from Waiting
		to f
		condition since ( C ) == i
	}
	clock C
	input context { }
	output context { }
}

operation clone_normal_Movement_Found_entry_j_2_2_t_2_2_op_8 ( ) {
	requires IctrEvars_Movement initial i
	final f
	transition t {
		from i
		to f
		action $ flag
	}
	input context { }
	output context { uses I_events_normal_Movement_Found_entry_j_2_2_t_2_2_outEvs_13 }
}

operation clone_waitOp_9 ( i : nat
) {
	requires IctrEvars_Movement initial i0
	state Waiting {
		initial i
		state EmptyCycle {
		}
		transition t {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_clone_waitOp_9_Waiting_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( since ( C ) == i )
			action exec ; ( odometerF = true ; ( turnF = true ; ( obstacleF = true ; ( resumeF = true ; stopF = true ) ) ) )
		}
	}
	final f
	transition t {
		from i0
		to Waiting
		action # C
	}
	transition t2 {
		from Waiting
		to f
		condition since ( C ) == i
	}
	clock C
	input context { }
	output context { }
}

operation clone_waitOp_10 ( i : nat
) {
	requires IctrEvars_Movement initial i0
	state Waiting {
		initial i
		state EmptyCycle {
		}
		transition t {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_clone_waitOp_10_Waiting_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( since ( C ) == i )
			action exec ; ( odometerF = true ; ( turnF = true ; ( obstacleF = true ; ( resumeF = true ; stopF = true ) ) ) )
		}
	}
	final f
	transition t {
		from i0
		to Waiting
		action # C
	}
	transition t2 {
		from Waiting
		to f
		condition since ( C ) == i
	}
	clock C
	input context { }
	output context { }
}

operation clone_normal_Movement_Avoiding_entry_j_3_3_t_3_3_op_11 ( ) {
	requires IctrEvars_Movement initial i
	final f
	transition t {
		from i
		to f
		action skip
	}
	input context { }
	output context { }
}

operation clone_normal_Movement_Avoiding_entry_i_t_op_12 ( ) {
	requires I_req_normal_Movement_Avoiding_entry_i_t_localVars_17 requires IctrEvars_Movement initial i
	junction j
	final f
	transition tr1 {
		from i
		to j
	}
	transition tr2 {
		from j
		to j
		condition not ( $ odometer /\ odometerF )
		action exec ; ( odometerF = true ; ( turnF = true ; ( obstacleF = true ; ( resumeF = true ; stopF = true ) ) ) )
	}
	transition tr3 {
		from j
		to f
		condition ( $ odometer ? d0 /\ odometerF )
		action odometerF = false
	}
	input context { uses I_events_normal_Movement_Avoiding_entry_i_t_inpEvs_17 }
	output context { }
}

