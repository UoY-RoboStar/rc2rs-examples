package pre_pkg_main_sim 
interface I_clone_waitOp_9_softwareOps_clone_normal_FinderM_Returning_t4_op {
	clone_waitOp_9 ( i : nat )
}

interface I_events_normal_FinderM_Returning_t4_op_outEvs_1 {
	event land
}

interface I_clone_waitOp_12_softwareOps_clone_normal_FinderM_Returning_t4_op {
	clone_waitOp_12 ( i : nat )
}

interface req_normal_FinderM_Returning_t4_op_localVars_1 {
	const TURN : nat = 1 , DELIVERY : nat = 2
}

interface I_clone_normal_FinderM_Returning_t4_op_j_3_6_t_3_6_op_5_softwareOps_clone_normal_FinderM_Returning_t4_op {
	clone_normal_FinderM_Returning_t4_op_j_3_6_t_3_6_op_5 ( )
}

interface req_normal_FinderM_Returning_t4_op_platformOps_clone_normal_FinderM_Returning_t4_op {
	turnBack ( )
}
 
interface I_events_normal_FinderM_Looking_t2_op_outEvs_2 {
	event land
}

interface req_normal_FinderM_Delivering_entry_localVars_3 {
	const DELIVERY : nat = 2
}

interface I_clone_waitOp_8_softwareOps_clone_normal_FinderM_Delivering_entry {
	clone_waitOp_8 ( i : nat )
}

interface I_clone_waitOp_7_softwareOps_clone_normal_FinderM_Delivering_t3_op {
	clone_waitOp_7 ( i : nat )
}

interface req_normal_FinderM_Delivering_t3_op_platformOps_clone_normal_FinderM_Delivering_t3_op {
	turnBack ( )
	move ( lv : nat )
}

interface I_clone_normal_FinderM_Delivering_t3_op_i_t_op_10_softwareOps_clone_normal_FinderM_Delivering_t3_op {
	clone_normal_FinderM_Delivering_t3_op_i_t_op_10 ( )
}

interface I_events_normal_FinderM_Delivering_t3_op_outEvs_4 {
	event takeoff
}

interface req_normal_FinderM_Delivering_t3_op_localVars_4 {
	const TURN : nat = 1 , LV : nat , TOP : nat = 1
}

interface I_clone_waitOp_11_softwareOps_clone_normal_FinderM_Delivering_t3_op {
	clone_waitOp_11 ( i : nat )
}

interface I_clone_waitOp_6_softwareOps_clone_normal_FinderM_Off_t1_op {
	clone_waitOp_6 ( i : nat )
}

interface I_events_normal_FinderM_Off_t1_op_outEvs_5 {
	event takeoff
}

interface req_normal_FinderM_Off_t1_op_localVars_5 {
	const TOP : nat = 1
}

interface I_clone_normal_FinderM_Off_t1_op_i_t_op_13_softwareOps_clone_normal_FinderM_Off_t1_op {
	clone_normal_FinderM_Off_t1_op_i_t_op_13 ( )
}

interface I_events_normal_FinderM_Returning_t4_op_j_3_6_t_3_6_outEvs_6 {
	event land
}

interface I_events_normal_FinderM_Delivering_t3_op_i_t_outEvs_11 {
	event takeoff
}

interface I_events_normal_FinderM_Off_t1_op_i_t_outEvs_14 {
	event takeoff
}

interface I_clone_normal_FinderM_Looking_t2_op_FinderM {
	clone_normal_FinderM_Looking_t2_op ( )
}

interface I_clone_normal_FinderM_Delivering_t3_op_FinderM {
	clone_normal_FinderM_Delivering_t3_op ( )
}

interface IctrEvars_FinderM {
	var foundF : boolean = true , originF : boolean = true
}

interface I_clone_normal_FinderM_Delivering_entry_FinderM {
	clone_normal_FinderM_Delivering_entry ( )
}

interface Camera_inpEvs_FinderM {
	event found
	event origin
}

interface I_clone_normal_FinderM_Returning_t4_op_FinderM {
	clone_normal_FinderM_Returning_t4_op ( )
}

interface I_clone_normal_FinderM_Off_t1_op_FinderM {
	clone_normal_FinderM_Off_t1_op ( )
}

interface Moving_platformOps_FinderM {
	move ( lv : nat )
	turnBack ( )
}

interface Flying_outEvs_FinderM {
	event takeoff
	event land
}


interface Moving {
	move ( lv : nat )
	turnBack ( )
}

interface Camera {
	event found
event origin
}

interface Flying {
	event takeoff
	event land
}

stm FinderM {
	uses IctrEvars_FinderM 
	requires I_clone_normal_FinderM_Returning_t4_op_FinderM 
	requires I_clone_normal_FinderM_Looking_t2_op_FinderM 
	requires I_clone_normal_FinderM_Delivering_entry_FinderM 
	requires I_clone_normal_FinderM_Delivering_t3_op_FinderM 
	requires I_clone_normal_FinderM_Off_t1_op_FinderM 
	const DELIVERY : nat = 2
	const LV : nat
	const TOP : nat = 1
	const TURN : nat = 1
	input context { uses Camera }
	output context { requires Moving uses Flying }
	cycleDef cycle == 1
	initial i0
	state Off {
		initial i
		state EmptyCycle {
		}
		transition tOff {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_FinderM_Off_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( true )
			action exec ; ( originF = true ; foundF = true )
		}
	}
	state Looking {
		initial i
		state EmptyCycle {
		}
		transition tLooking {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_FinderM_Looking_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( true /\ ( ( $ found /\ foundF ) ) )
			action exec ; ( originF = true ; foundF = true )
		}
		entry $ move ( LV )
	}
	state Delivering {
		initial i
		state EmptyCycle {
		}
		transition tDelivering {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_FinderM_Delivering_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( true )
			action exec ; ( originF = true ; foundF = true )
		}
		entry clone_normal_FinderM_Delivering_entry ( )
	}
	state Returning {
		initial i
		state EmptyCycle {
		}
		transition tReturning {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_FinderM_Returning_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( true /\ ( ( $ origin /\ originF ) ) )
			action exec ; ( originF = true ; foundF = true )
		}
	}
	transition t0 {
		from i0
		to Off
	}
	transition t1 {
		from Off
		to Looking
		action clone_normal_FinderM_Off_t1_op ( )
	}
	transition t2 {
		from Looking
		to Delivering
		condition ( $ found /\ foundF )
		action clone_normal_FinderM_Looking_t2_op ( ) ; foundF = false
	}
	transition t3 {
		from Delivering
		to Returning
		action clone_normal_FinderM_Delivering_t3_op ( )
	}
	transition t4 {
		from Returning
		to Off
		condition ( $ origin /\ originF )
		action clone_normal_FinderM_Returning_t4_op ( ) ; originF = false
	}
}

operation clone_normal_FinderM_Returning_t4_op ( ) {
	requires req_normal_FinderM_Returning_t4_op_localVars_1 requires I_clone_normal_FinderM_Returning_t4_op_j_3_6_t_3_6_op_5_softwareOps_clone_normal_FinderM_Returning_t4_op requires I_clone_waitOp_9_softwareOps_clone_normal_FinderM_Returning_t4_op requires I_clone_waitOp_12_softwareOps_clone_normal_FinderM_Returning_t4_op requires IctrEvars_FinderM initial i
	junction j_4_2
	junction j_3_6
	junction j_2_7
	final f
	transition t {
		from i
		to j_4_2
		action $ turnBack ( )
	}
	transition t_4_2 {
		from j_4_2
		to j_3_6
		action clone_waitOp_12 ( TURN )
	}
	transition t_3_6 {
		from j_3_6
		to j_2_7
		action clone_normal_FinderM_Returning_t4_op_j_3_6_t_3_6_op_5 ( )
	}
	transition t_2_7 {
		from j_2_7
		to f
		action clone_waitOp_9 ( DELIVERY )
	}
	input context { }
	output context { uses I_events_normal_FinderM_Returning_t4_op_outEvs_1 requires req_normal_FinderM_Returning_t4_op_platformOps_clone_normal_FinderM_Returning_t4_op }
}

operation clone_normal_FinderM_Looking_t2_op ( ) {
	requires IctrEvars_FinderM initial i
	final f
	transition t {
		from i
		to f
		action $ land
	}
	input context { }
	output context { uses I_events_normal_FinderM_Looking_t2_op_outEvs_2 }
}

operation clone_normal_FinderM_Delivering_entry ( ) {
	requires req_normal_FinderM_Delivering_entry_localVars_3 requires I_clone_waitOp_8_softwareOps_clone_normal_FinderM_Delivering_entry requires IctrEvars_FinderM initial i
	final f
	transition t {
		from i
		to f
		action clone_waitOp_8 ( DELIVERY )
	}
	input context { }
	output context { }
}

operation clone_normal_FinderM_Delivering_t3_op ( ) {
	requires req_normal_FinderM_Delivering_t3_op_localVars_4 requires I_clone_waitOp_7_softwareOps_clone_normal_FinderM_Delivering_t3_op requires I_clone_normal_FinderM_Delivering_t3_op_i_t_op_10_softwareOps_clone_normal_FinderM_Delivering_t3_op requires I_clone_waitOp_11_softwareOps_clone_normal_FinderM_Delivering_t3_op requires IctrEvars_FinderM initial i
	junction j_5_3
	junction j_4_5
	junction j_3_8
	junction j_2_9
	final f
	transition t {
		from i
		to j_5_3
		action clone_normal_FinderM_Delivering_t3_op_i_t_op_10 ( )
	}
	transition t_5_3 {
		from j_5_3
		to j_4_5
		action clone_waitOp_7 ( TOP )
	}
	transition t_4_5 {
		from j_4_5
		to j_3_8
		action $ turnBack ( )
	}
	transition t_3_8 {
		from j_3_8
		to j_2_9
		action clone_waitOp_11 ( TURN )
	}
	transition t_2_9 {
		from j_2_9
		to f
		action $ move ( LV )
	}
	input context { }
	output context { uses I_events_normal_FinderM_Delivering_t3_op_outEvs_4 requires req_normal_FinderM_Delivering_t3_op_platformOps_clone_normal_FinderM_Delivering_t3_op }
}

operation clone_normal_FinderM_Off_t1_op ( ) {
	requires req_normal_FinderM_Off_t1_op_localVars_5 requires I_clone_waitOp_6_softwareOps_clone_normal_FinderM_Off_t1_op requires I_clone_normal_FinderM_Off_t1_op_i_t_op_13_softwareOps_clone_normal_FinderM_Off_t1_op requires IctrEvars_FinderM initial i
	junction j_2_4
	final f
	transition t {
		from i
		to j_2_4
		action clone_normal_FinderM_Off_t1_op_i_t_op_13 ( )
	}
	transition t_2_4 {
		from j_2_4
		to f
		action clone_waitOp_6 ( TOP )
	}
	input context { }
	output context { uses I_events_normal_FinderM_Off_t1_op_outEvs_5 }
}

operation clone_normal_FinderM_Returning_t4_op_j_3_6_t_3_6_op_5 ( ) {
	requires IctrEvars_FinderM initial i
	final f
	transition t {
		from i
		to f
		action $ land
	}
	input context { }
	output context { uses I_events_normal_FinderM_Returning_t4_op_j_3_6_t_3_6_outEvs_6 }
}

operation clone_waitOp_6 ( i : nat
) {
	requires IctrEvars_FinderM initial i0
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
			action exec ; ( originF = true ; foundF = true )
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
	requires IctrEvars_FinderM initial i0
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
			action exec ; ( originF = true ; foundF = true )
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

operation clone_waitOp_8 ( i : nat
) {
	requires IctrEvars_FinderM initial i0
	state Waiting {
		initial i
		state EmptyCycle {
		}
		transition t {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_clone_waitOp_8_Waiting_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( since ( C ) == i )
			action exec ; ( originF = true ; foundF = true )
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

operation clone_waitOp_9 ( i : nat
) {
	requires IctrEvars_FinderM initial i0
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
			action exec ; ( originF = true ; foundF = true )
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

operation clone_normal_FinderM_Delivering_t3_op_i_t_op_10 ( ) {
	requires IctrEvars_FinderM initial i
	final f
	transition t {
		from i
		to f
		action $ takeoff
	}
	input context { }
	output context { uses I_events_normal_FinderM_Delivering_t3_op_i_t_outEvs_11 }
}

operation clone_waitOp_11 ( i : nat
) {
	requires IctrEvars_FinderM initial i0
	state Waiting {
		initial i
		state EmptyCycle {
		}
		transition t {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_clone_waitOp_11_Waiting_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( since ( C ) == i )
			action exec ; ( originF = true ; foundF = true )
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

operation clone_waitOp_12 ( i : nat
) {
	requires IctrEvars_FinderM initial i0
	state Waiting {
		initial i
		state EmptyCycle {
		}
		transition t {
			from i
			to EmptyCycle
		}
		transition tEmptyCycle_clone_waitOp_12_Waiting_EmptyCycle {
			from EmptyCycle
			to EmptyCycle
			condition not ( since ( C ) == i )
			action exec ; ( originF = true ; foundF = true )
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

operation clone_normal_FinderM_Off_t1_op_i_t_op_13 ( ) {
	requires IctrEvars_FinderM initial i
	final f
	transition t {
		from i
		to f
		action $ takeoff
	}
	input context { }
	output context { uses I_events_normal_FinderM_Off_t1_op_i_t_outEvs_14 }
}

module Rescue {
	connection Finder on land to Drone on land ( _async )
	connection Drone on found to Finder on found ( _async )
	connection Finder on takeoff to Drone on takeoff ( _async )
	connection Drone on origin to Finder on origin ( _async )
	robotic platform Drone {
		uses Flying uses Camera provides Moving }

	controller Finder {
		uses Flying uses Camera requires Moving opref Finder_ref_clone_normal_FinderM_Returning_t4_op = clone_normal_FinderM_Returning_t4_op
		opref Finder_ref_clone_normal_FinderM_Looking_t2_op = clone_normal_FinderM_Looking_t2_op
		opref Finder_ref_clone_normal_FinderM_Delivering_entry = clone_normal_FinderM_Delivering_entry
		opref Finder_ref_clone_normal_FinderM_Delivering_t3_op = clone_normal_FinderM_Delivering_t3_op
		opref Finder_ref_clone_normal_FinderM_Off_t1_op = clone_normal_FinderM_Off_t1_op
		opref Finder_ref_clone_normal_FinderM_Returning_t4_op_j_3_6_t_3_6_op_5 = clone_normal_FinderM_Returning_t4_op_j_3_6_t_3_6_op_5
		opref Finder_ref_clone_waitOp_6 = clone_waitOp_6
		opref Finder_ref_clone_waitOp_7 = clone_waitOp_7
		opref Finder_ref_clone_waitOp_8 = clone_waitOp_8
		opref Finder_ref_clone_waitOp_9 = clone_waitOp_9
		opref Finder_ref_clone_normal_FinderM_Delivering_t3_op_i_t_op_10 = clone_normal_FinderM_Delivering_t3_op_i_t_op_10
		opref Finder_ref_clone_waitOp_11 = clone_waitOp_11
		opref Finder_ref_clone_waitOp_12 = clone_waitOp_12
		opref Finder_ref_clone_normal_FinderM_Off_t1_op_i_t_op_13 = clone_normal_FinderM_Off_t1_op_i_t_op_13
		sref stm_ref0 = FinderM
		connection Finder on found to stm_ref0 on found
		connection stm_ref0 on land to Finder on land
		connection stm_ref0 on takeoff to Finder on takeoff

		connection Finder on origin to stm_ref0 on origin
		cycleDef cycle == 1
	}

	cycleDef cycle == 1
}

