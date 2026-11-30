package pre_pkg_MovementPkg_sim 
import pre_pkg_main_sim::Loc

interface req_normal_Movement_Exploring_entry_platformOps_clone_normal_Movement_Exploring_entry {
	moveForward ( )
} 

interface I_clone_waitOp_10_softwareOps_clone_normal_Movement_Exploring_entry {
	clone_waitOp_10 ( i : nat )
}

interface req_normal_Movement_Going_t6_op_clocks {
	clock T
}

interface req_normal_Movement_AvoidingAgain_t12_op_clocks {
	clock T
}

interface req_normal_Movement_Exploring_t21_op_clocks {
	clock T
}

interface I_events_normal_Movement_TryingAgain_t11_op_inpEvs_9 {
	event odometer : real
}

interface req_normal_Movement_TryingAgain_t11_op_localVars_9 {
	var d1 : real
}

interface IctrEvars_Movement {
	var resumeF : boolean = true , odometerF : boolean = true , obstacleF : boolean = true , stopF : boolean = true , turnF : boolean = true
}

interface req_normal_Movement_Found_entry_platformOps_clone_normal_Movement_Found_entry {
	stopOp ( )
}

interface I_clone_normal_Movement_Found_entry_j_2_3_t_2_3_op_9_softwareOps_clone_normal_Movement_Found_entry {
	clone_normal_Movement_Found_entry_j_2_3_t_2_3_op_9 ( )
}

interface I_events_normal_Movement_Found_entry_outEvs_10 {
	event flag
}

interface req_normal_Movement_AvoidingAgain_t13_op_clocks {
	clock T
}

interface req_normal_Movement_Avoiding_entry_platformOps_clone_normal_Movement_Avoiding_entry {
	changeDirection ( l : Loc )
}

interface I_events_normal_Movement_Avoiding_entry_inpEvs_12 {
	event odometer : real
}

interface req_normal_Movement_Avoiding_entry_localVars_12 {
	var d0 : real , l : Loc
}

interface I_clone_normal_Movement_Avoiding_entry_i_t_op_11_softwareOps_clone_normal_Movement_Avoiding_entry {
	clone_normal_Movement_Avoiding_entry_i_t_op_11 ( )
}

interface I_events_normal_Movement_Found_entry_j_2_3_t_2_3_outEvs_13 {
	event flag
}

interface I_events_normal_Movement_Avoiding_entry_i_t_inpEvs_15 {
	event odometer : real
}

interface I_req_normal_Movement_Avoiding_entry_i_t_localVars_15 {
	var d0 : real
}

interface I_clone_normal_Movement_Exploring_t21_op_softwareOps_Movement {
	clone_normal_Movement_Exploring_t21_op ( )
}

interface I_clone_normal_Movement_AvoidingAgain_t13_op_softwareOps_Movement {
	clone_normal_Movement_AvoidingAgain_t13_op ( )
}

interface I_clone_normal_Movement_TryingAgain_t11_op_softwareOps_Movement {
	clone_normal_Movement_TryingAgain_t11_op ( )
}

interface I_inpEvs_Movement {
	event obstacle : Loc
	event odometer : real
	event resume
	event turn : real 
	event stop
}

interface I_clone_normal_Movement_Exploring_entry_softwareOps_Movement {
	clone_normal_Movement_Exploring_entry ( )
}

interface I_clone_normal_Movement_Found_entry_softwareOps_Movement {
	clone_normal_Movement_Found_entry ( )
}

interface Operations_platformOps_Movement {
	stopOp ( )
	moveForward ( )
	reverse ( )
	moveTowards ( a : real )
	changeDirection ( l : Loc )
}

interface I_clone_normal_Movement_AvoidingAgain_t12_op_softwareOps_Movement {
	clone_normal_Movement_AvoidingAgain_t12_op ( )
}

interface I_clone_normal_Movement_Avoiding_entry_softwareOps_Movement {
	clone_normal_Movement_Avoiding_entry ( )
}

interface I_clone_normal_Movement_Going_t6_op_softwareOps_Movement {
	clone_normal_Movement_Going_t6_op ( )
}

interface I_outEvs_Movement{
	event flag
}

stm Movement {
	uses IctrEvars_Movement requires I_clone_normal_Movement_Exploring_entry_softwareOps_Movement requires I_clone_normal_Movement_Going_t6_op_softwareOps_Movement requires I_clone_normal_Movement_AvoidingAgain_t12_op_softwareOps_Movement requires I_clone_normal_Movement_Exploring_t21_op_softwareOps_Movement requires I_clone_normal_Movement_TryingAgain_t11_op_softwareOps_Movement requires I_clone_normal_Movement_Found_entry_softwareOps_Movement requires I_clone_normal_Movement_AvoidingAgain_t13_op_softwareOps_Movement requires I_clone_normal_Movement_Avoiding_entry_softwareOps_Movement const lv : real , evadeTime : int , stuckDist : real , outPeriod : int
	var a : real , d0 : real , d1 : real
	var l : Loc
	clock T
	input context { uses I_inpEvs_Movement }
	output context { requires Operations_platformOps_Movement uses I_outEvs_Movement}
	cycleDef cycle == 1
	initial i1
	state Exploring {
		initial i
		state EmptyCycle {
		}
		transition tExploring {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_Movement_Exploring_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( ( ( ( true /\ ( ( $ resume /\ resumeF ) ) ) \/ ( true /\ ( ( $ obstacle ? l /\ obstacleF ) ) ) ) \/ ( true /\ ( ( $ stop /\ stopF ) ) ) ) \/ ( true /\ ( ( $ turn ? a /\ turnF ) ) ) )
			action exec ; ( turnF = true ; ( stopF = true ; ( obstacleF = true ; ( odometerF = true ; resumeF = true ) ) ) )
		}
		entry clone_normal_Movement_Exploring_entry ( )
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
			action exec ; ( turnF = true ; ( stopF = true ; ( obstacleF = true ; ( odometerF = true ; resumeF = true ) ) ) )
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
			condition not ( ( ( true /\ ( ( $ turn ? a /\ turnF ) ) ) \/ ( true /\ ( ( $ obstacle ? l /\ obstacleF ) ) ) ) \/ ( true /\ ( ( $ stop /\ stopF ) ) ) )
			action exec ; ( turnF = true ; ( stopF = true ; ( obstacleF = true ; ( odometerF = true ; resumeF = true ) ) ) )
		}
		entry $ moveTowards ( a )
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
			condition not ( ( ( since ( T ) > evadeTime /\ ( ( $ turn ? a /\ turnF ) ) ) \/ ( since ( T ) > evadeTime /\ ( ( $ stop /\ stopF ) ) ) ) \/ ( since ( T ) > evadeTime /\ ( ( $ resume /\ resumeF ) ) ) )
			action exec ; ( turnF = true ; ( stopF = true ; ( obstacleF = true ; ( odometerF = true ; resumeF = true ) ) ) )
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
			condition not ( ( ( ( true /\ ( ( $ resume /\ resumeF ) ) ) \/ ( true /\ ( ( $ turn ? a /\ turnF ) ) ) ) \/ ( true /\ ( ( $ obstacle ? l /\ obstacleF ) ) ) ) \/ ( true /\ ( ( $ stop /\ stopF ) ) ) )
			action exec ; ( turnF = true ; ( stopF = true ; ( obstacleF = true ; ( odometerF = true ; resumeF = true ) ) ) )
		}
		entry $ moveTowards ( a )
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
			condition not ( ( ( ( true /\ ( ( $ stop /\ stopF ) ) ) \/ ( d1 - d0 > stuckDist ) ) \/ ( d1 - d0 <= stuckDist ) ) \/ ( true /\ ( ( $ resume /\ resumeF ) ) ) )
			action exec ; ( turnF = true ; ( stopF = true ; ( obstacleF = true ; ( odometerF = true ; resumeF = true ) ) ) )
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
			condition not ( ( ( since ( T ) > outPeriod /\ ( ( $ turn ? a /\ turnF ) ) ) \/ ( since ( T ) > outPeriod /\ ( ( $ stop /\ stopF ) ) ) ) \/ ( since ( T ) > outPeriod /\ ( ( $ resume /\ resumeF ) ) ) )
			action exec ; ( turnF = true ; ( stopF = true ; ( obstacleF = true ; ( odometerF = true ; resumeF = true ) ) ) )
		}
		entry $ reverse ( )
	}
	transition t1 {
		from i1
		to Exploring
	}
	transition t0 {
		from Exploring
		to Exploring
		condition ( $ resume /\ resumeF )
		action resumeF = false
	}
	transition t21 {
		from Exploring
		to Avoiding
		condition ( $ obstacle ? l /\ obstacleF )
		action clone_normal_Movement_Exploring_t21_op ( ); obstacleF=false
	}
	transition t15 {
		from Exploring
		to Found
		condition ( $ stop /\ stopF )
		action stopF = false
	}
	transition t2 {
		from Exploring
		to Going
		condition ( $ turn ? a /\ turnF )
		action turnF = false
	}
	transition t5 {
		from Found
		to j1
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
		condition ( $ obstacle ? l /\ obstacleF )
		action clone_normal_Movement_Going_t6_op ( ); obstacleF = false
	}
	transition t4 {
		from Going
		to Found
		condition ( $ stop /\ stopF )
		action stopF = false
	}
	transition t7 {
		from Avoiding
		to TryingAgain
		condition ($ turn ? a /\ turnF) /\  since ( T ) > evadeTime
      action turnF = false
	}
	transition t18 {
		from Avoiding
		to Found
	    condition ($stop /\ stopF) /\ since(T) > evadeTime	
	    action stopF = false
	
	}
	transition t19 {
		from Avoiding
		to Exploring
		condition ($resume /\ resumeF) /\ since(T) > evadeTime
		action resumeF = false
	}
	transition t10 {
		from TryingAgain
		to Exploring
		condition ( $ resume /\ resumeF )
		action resumeF = false
	}
	transition t8 {
		from TryingAgain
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
		condition d1 - d0 > stuckDist
		action clone_normal_Movement_AvoidingAgain_t12_op ( )
	}
	transition t13 {
		from AvoidingAgain
		to GettingOut
		condition d1 - d0 <= stuckDist
		action clone_normal_Movement_AvoidingAgain_t13_op ( )
	}
	transition t22 {
		from AvoidingAgain
		to Exploring
		condition ( $ resume /\ resumeF )
		action resumeF = false
	}
	transition t14 {
		from GettingOut
		to Going
		condition ($turn ? a /\ turnF) /\ since(T) > outPeriod
		action turnF = false
	}
	transition t16 {
		from GettingOut
		to Found
		condition ($stop /\ stopF) /\ since(T) > outPeriod
		action stopF = false
	}
	transition t20 {
		from GettingOut
		to Exploring
		condition ($resume /\ resumeF) /\ since(T) > outPeriod
		action resumeF = false
	}
}

operation clone_normal_Movement_Exploring_entry ( ) {
	requires I_clone_waitOp_10_softwareOps_clone_normal_Movement_Exploring_entry requires IctrEvars_Movement initial i
	junction j_2_4
	final f
	transition t {
		from i
		to j_2_4
		action $ moveForward ( )
	}
	transition t_2_4 {
		from j_2_4
		to f
		action clone_waitOp_10 ( 1 )
	}
	input context { }
	output context { requires req_normal_Movement_Exploring_entry_platformOps_clone_normal_Movement_Exploring_entry }
}

operation clone_normal_Movement_Going_t6_op ( ) {
	requires req_normal_Movement_Going_t6_op_clocks requires IctrEvars_Movement initial i
	final f
	transition t {
		from i
		to f
		action # T
	}
	input context { }
	output context { }
}

operation clone_normal_Movement_AvoidingAgain_t12_op ( ) {
	requires req_normal_Movement_AvoidingAgain_t12_op_clocks requires IctrEvars_Movement initial i
	final f
	transition t {
		from i
		to f
		action # T
	}
	input context { }
	output context { }
}

operation clone_normal_Movement_Exploring_t21_op ( ) {
	requires req_normal_Movement_Exploring_t21_op_clocks requires IctrEvars_Movement initial i
	final f
	transition t {
		from i
		to f
		action # T
	}
	input context { }
	output context { }
}

operation clone_normal_Movement_TryingAgain_t11_op ( ) {
	requires req_normal_Movement_TryingAgain_t11_op_localVars_9 requires IctrEvars_Movement initial i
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
		action exec ; ( turnF = true ; ( stopF = true ; ( obstacleF = true ; ( odometerF = true ; resumeF = true ) ) ) )
	}
	transition tr3 {
		from j
		to f
		condition ( $ odometer ? d1 /\ odometerF )
		action odometerF = false
	}
	input context { uses I_events_normal_Movement_TryingAgain_t11_op_inpEvs_9 }
	output context { }
}

operation clone_normal_Movement_Found_entry ( ) {
	requires I_clone_normal_Movement_Found_entry_j_2_3_t_2_3_op_9_softwareOps_clone_normal_Movement_Found_entry requires IctrEvars_Movement initial i
	junction j_2_3
	final f
	transition t {
		from i
		to j_2_3
		action $ stopOp ( )
	}
	transition t_2_3 {
		from j_2_3
		to f
		action clone_normal_Movement_Found_entry_j_2_3_t_2_3_op_9 ( )
	}
	input context { }
	output context { uses I_events_normal_Movement_Found_entry_outEvs_10 requires req_normal_Movement_Found_entry_platformOps_clone_normal_Movement_Found_entry }
}

operation clone_normal_Movement_AvoidingAgain_t13_op ( ) {
	requires req_normal_Movement_AvoidingAgain_t13_op_clocks requires IctrEvars_Movement initial i
	final f
	transition t {
		from i
		to f
		action # T
	}
	input context { }
	output context { }
}

operation clone_normal_Movement_Avoiding_entry ( ) {
	requires req_normal_Movement_Avoiding_entry_localVars_12 requires I_clone_normal_Movement_Avoiding_entry_i_t_op_11_softwareOps_clone_normal_Movement_Avoiding_entry requires IctrEvars_Movement initial i
	junction j_2_2
	final f
	transition t {
		from i
		to j_2_2
		action clone_normal_Movement_Avoiding_entry_i_t_op_11 ( )
	}
	transition t_2_2 {
		from j_2_2
		to f
		action $ changeDirection ( l )
	}
	input context { uses I_events_normal_Movement_Avoiding_entry_inpEvs_12 }
	output context { requires req_normal_Movement_Avoiding_entry_platformOps_clone_normal_Movement_Avoiding_entry }
}

operation clone_normal_Movement_Found_entry_j_2_3_t_2_3_op_9 ( ) {
	requires IctrEvars_Movement initial i
	final f
	transition t {
		from i
		to f
		action $ flag
	}
	input context { }
	output context { uses I_events_normal_Movement_Found_entry_j_2_3_t_2_3_outEvs_13 }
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
			action exec ; ( turnF = true ; ( stopF = true ; ( obstacleF = true ; ( odometerF = true ; resumeF = true ) ) ) )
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

operation clone_normal_Movement_Avoiding_entry_i_t_op_11 ( ) {
	requires I_req_normal_Movement_Avoiding_entry_i_t_localVars_15 requires IctrEvars_Movement initial i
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
		action exec ; ( turnF = true ; ( stopF = true ; ( obstacleF = true ; ( odometerF = true ; resumeF = true ) ) ) )
	}
	transition tr3 {
		from j
		to f
		condition ( $ odometer ? d0 /\ odometerF )
		action odometerF = false
	}
	input context { uses I_events_normal_Movement_Avoiding_entry_i_t_inpEvs_15 }
	output context { }
}

