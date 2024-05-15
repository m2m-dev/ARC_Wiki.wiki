## API List
</details>

<details><summary>### 1. Admin</summary>


> * **GET** /api/v1/admin/ap_css_month **_Get list ap css month._**


> * **POST** /api/v1/admin/ap_css_month **_change check ap css month._**


> * **GET** /api/v1/admin/ap_css_entry **_Get list ap css entry._**


> * **POST** /api/v1/admin/ap_css_entry **_store ap css entry._**


> * **DELETE** /api/v1/admin/ap_css_entry **_delete ap css entry._**


> * **GET** /api/v1/admin/ap_css_no_entry **_Get list ap css no entry._**


> * **GET** /api/v1/admin/ap_css_entried **_Get list ap css entried._**


> * **POST** /api/v1/admin/ap_css_form **_store ap css form._**


> * **POST** /api/v1/admin/ap_css_entry_form **_store ap css entry form._**


> * **GET** /api/v1/admin/ap_keiri **_Get list list ap keiri._**


> * **GET** /api/v1/admin/ap_keiri_mikankou **_Get list list ap keiri mikankou._**


> * **GET** /api/v1/admin/ap_keiri_minyuukin **_Get list list ap keiri minyuukin._**


> * **GET** /api/v1/admin/ap_css_main **_Get list ap css main._**


> * **GET** /api/v1/admin/branch_office_editing **_Get list list offices._**


> * **POST** /api/v1/admin/branch_office_editing **_Store new a office._**


> * **GET** /api/v1/admin/branch_office_editing/{office} **_Get detail a office._**


> * **PUT** /api/v1/admin/branch_office_editing/{office} **_Update a equipment master._**


> * **DELETE** /api/v1/admin/branch_office_editing/{office} **_Delete a office account._**


> * **POST** /api/v1/admin/edit-team **_Edit team._**


> * **GET** /api/v1/admin/entry_list_item **_Get entry list item._**


> * **POST** /api/v1/admin/entry_list_item **_Store new a mphone._**


> * **GET** /api/v1/admin/entry_list_item/{listItem} **_Get detail a list item._**


> * **PUT** /api/v1/admin/entry_list_item/{listItem} **_Update a list item._**


> * **PUT** /api/v1/admin/entry_list_item/{listItem}/sort **_Update sort for a list item._**


> * **GET** /api/v1/admin/kengen_master **_Get list kengen master._**


> * **POST** /api/v1/admin/kengen_master **_Store new a kengen master._**


> * **GET** /api/v1/admin/kengen_master/entry **_Get list kengen master entry._**


> * **PUT** /api/v1/admin/kengen_master/{kengenMaster} **_Update a mail diff._**


> * **GET** /api/v1/admin/list_mphone **_Get list mphone._**


> * **POST** /api/v1/admin/list_mphone **_Store new a mphone._**


> * **GET** /api/v1/admin/list_mphone/{mphone} **_Get detail a mphone._**


> * **PUT** /api/v1/admin/list_mphone/{mphone} **_Update a mphone._**


> * **DELETE** /api/v1/admin/list_mphone/{mphone} **_Delete a mphone._**


> * **GET** /api/v1/admin/mail_sending_setting **_Get list mail sending setting._**


> * **POST** /api/v1/admin/mail_sending_setting **_Store new a mail send setting._**


> * **GET** /api/v1/admin/mail_sending_setting/{mailevent} **_Get detail a mailevent._**


> * **PUT** /api/v1/admin/mail_sending_setting/{eventId} **_Update a mailevent._**


> * **POST** /api/v1/admin/mail_sending_setting/target **_Store new a mail target._**


> * **GET** /api/v1/admin/mail_sending_setting/target/{mailtarget} **_Get detail a mail target._**


> * **PUT** /api/v1/admin/mail_sending_setting/target/{mailtarget} **_Update a mail target._**


> * **POST** /api/v1/admin/mail_sending_setting/diff **_Store new a mail diff._**


> * **GET** /api/v1/admin/mail_sending_setting/diff/{maildiff} **_Get detail a mail diff._**


> * **PUT** /api/v1/admin/mail_sending_setting/diff/{maildiff} **_Update a mail diff._**


> * **GET** /api/v1/admin/staff/work_type **_Get list work type of staff._**


> * **PUT** /api/v1/admin/staff/work_type/{staff} **_update work type of staff._**


> * **GET** /api/v1/admin/edit_staff_order **_Get list staff._**


> * **POST** /api/v1/admin/edit_staff_order/position **_Update position an staff._**
</details>

<details><summary>### 2. Master Data</summary>


> * **GET** /api/v1/admin/entry_list_item/master **_Get master carrier for list mphone._**


> * **GET** /api/v1/admin/list_mphone/carrier/master **_Get master carrier for list mphone._**


> * **GET** /api/v1/admin/staff/work_type/master **_Get master work type of staff._**


> * **GET** /api/v1/auditing_revisions/type **_Get auditing type list._**


> * **GET** /api/v1/business_trip/master_expenses **_Get master trip expenses list (Screen 1)._**


> * **GET** /api/v1/dashboard/solar_simulator/group/master **_Get list group._**


> * **GET** /api/v1/dashboard/solar_simulator/metpv_project/metpvchiten/master **_Get list chiten._**


> * **GET** /api/v1/dashboard/solar_simulator/metpv_project/metpvhougaku/master **_Get list hougaku._**


> * **DELETE** /api/v1/files/{file} **_Delete a file._**

> * **GET** /api/v1/infor_menu/staff/master **_Get list staff._**


> * **GET** /api/v1/infor_menu/expense_list/place/master **_Get list palce._**


> * **GET** /api/v1/infor_menu/license/master **_Get list license._**


> * **GET** /api/v1/infor_menu/list_staff/branch/master **_Get list branch._**


> * **GET** /api/v1/infor_menu/list_staff/dep/master **_Get list dep._**


> * **GET** /api/v1/infor_menu/list_staff/post/master **_Get list post._**


> * **GET** /api/v1/infor_menu/list_staff/job/master **_Get list job._**


> * **GET** /api/v1/infor_menu/list_staff/place/master **_Get list place._**


> * **GET** /api/v1/infor_menu/list_staff/employ/master **_Get list employ._**


> * **GET** /api/v1/infor_menu/list_staff/manager/master **_Get list manager._**


> * **GET** /api/v1/tire_shop/master **_Get list tire shop._**


> * **GET** /api/v1/map/followup/datasource/master **_Get form datasource for create/update follow up._**


> * **GET** /api/v1/no_code_old/menu/setting/table/master **_Get list table parent._**


> * **GET** /api/v1/no_code_old/table/master **_Get form template for create/update._**


> * **GET** /api/v1/dashboard/password_manager/category/master **_Get list category._**


> * **GET** /api/v1/dashboard/password_manager/staff/master **_Get list staff._**


> * **GET** /api/v1/dashboard/password_manager/staff_review/master **_Get list staff for review._**


> * **GET** /api/v1/sale/report/form **_Regular Report form data._**


> * **GET** /api/v1/staff **_Get Staffs list._**


> * **GET** /api/v1/staff/sales **_Get sales list._**


> * **GET** /api/v1/staff/teams **_Get teams list._**


> * **GET** /api/v1/staff/departments **_Get departments list._**

</details>

<details><summary>### 3. Auditing Revisions</summary>


> * **GET** /api/v1/auditing_revisions **_Get history auditing list._**

</details>

<details><summary>### 4. Auth</summary>


> * **POST** /api/v1/login **_Log in a user 213._**


> * **POST** /api/v1/login/two_factor_authentication **_Login confirm two factor authentication._**


> * **POST** /api/v1/logout **_Log out a user._**


> * **POST** /api/v1/forgot_password **_Initiates the forgot password process by sending an email to the user._**


> * **POST** /api/v1/reset_password **_Reset a user's password based on the provided token and new password._**


> * **POST** /api/v1/change_password **_Change password a new user with token._**

</details>

<details><summary>### 5. Business Trip</summary>


> * **GET** /api/v1/business_trip **_Get business trip list (Screen 0)._**


> * **POST** /api/v1/business_trip **_Store a new business trip record (Screen 1)._**


> * **GET** /api/v1/business_trip/{businessTrip} **_Show a business trip record (Screen 1)._**


> * **PUT** /api/v1/business_trip/{businessTrip} **_Update a business trip record (Screen 1)._**


> * **DELETE** /api/v1/business_trip/{businessTrip} **_Delete a business trip record._**


> * **GET** /api/v1/business_trip/expenses **_Get business trip expenses list (Screen 2)._**


> * **GET** /api/v1/business_trip/expenses_approved **_Get business trip expenses approval payment list (Screen 3)._**


> * **POST** /api/v1/business_trip/expenses_approved **_Approval trip expenses (Screen 2)._**


> * **POST** /api/v1/business_trip/expenses_payment **_Payment trip expenses (Screen 3)._**


> * **GET** /api/v1/business_trip/expenses_paid **_Payment trip expenses paid list (Screen 4)._**


> * **GET** /api/v1/business_trip/expenses_paid/{approvalId} **_Payment trip expenses paid by approval id list (Screen 3)._**

</details>

<details><summary>### 6. Report Sale Vehicle</summary>


> * **GET** /api/v1/sale/vehicle/report/entry_check/weeks **_Get week list._**


> * **GET** /api/v1/sale/vehicle/report/daily_report/get_staff_short **_Get staff list for select box in vehicle daily report._**

> * **GET** /api/v1/sale/vehicle/report/accidents **_Get accident list._**

> * **POST** /api/v1/sale/vehicle/report/accidents **_Create a new accident record._**

> * **GET** /api/v1/sale/vehicle/report/accidents/{accident} **_Get accident detail._**

> * **PUT** /api/v1/sale/vehicle/report/accidents/{accident} **_Update an existing accident record._**


> * **PUT** /api/v1/sale/vehicle/report/accidents/{accident}/after_comment **_Update after comment._**

> * **PUT** /api/v1/sale/vehicle/report/accidents/{accident}/send_president **_Send to president._**

> * **POST** /api/v1/sale/vehicle/report/accidents/{accident}/file_register **_Upload accident file._**

> * **PUT** /api/v1/sale/vehicle/report/accidents/{accident}/president_confirmations **_President confirmations._**

> * **GET** /api/v1/sale/vehicle/report/expenses **_Get vehicle expenses._**

> * **GET** /api/v1/sale/vehicle/report/expenses/detail **_Get vehicle expense detail._**

> * **GET** /api/v1/sale/vehicle/report/vehicles **_Get listing vehicles._**

> * **GET** /api/v1/sale/vehicle/report/information **_Get vehicle information list._**

> * **GET** /api/v1/sale/vehicle/report/heavy_machines **_Get heavy machine list._**

> * **GET** /api/v1/sale/vehicle/report/oil_change **_Get list vehicle oil change._**

> * **GET** /api/v1/sale/vehicle/report/heavy_machinery/maintenance_status **_Get heavy machinery maintenance status._**

> * **GET** /api/v1/sale/vehicle/report/heavy_machinery/maintenance_interval **_Get heavy machinery maintenance interval._**

> * **GET** /api/v1/sale/vehicle/report/damage_reports **_Get damage reports._**

> * **GET** /api/v1/sale/vehicle/report/accidents/cars **_Get cars._**

> * **GET** /api/v1/sale/vehicle/report/entry_check **_Get info vehicle check._**

> * **POST** /api/v1/sale/vehicle/report/entry_check **_Create entry vehicle check._**

> * **GET** /api/v1/sale/vehicle/report/check_list **_Get check list._**

> * **GET** /api/v1/sale/vehicle/report/daily_report/vehicles **_Get vehicles for daily report._**

> * **GET** /api/v1/sale/vehicle/report/daily_report/get_last_meter **_Get last meter._**

> * **GET** /api/v1/sale/vehicle/report/individual_management **_Get individual management info._**

> * **PUT** /api/v1/sale/vehicle/report/individual_management/{ventry} **_Update ventry fields._**

> * **POST** /api/v1/sale/vehicle/report/individual_management/file **_Upload vehicle management file._**

> * **GET** /api/v1/sale/vehicle/report/daily_report_list **_Get daily report list._**

> * **POST** /api/v1/sale/vehicle/report/daily_report_list/entry **_Vehicle daily report registration process._**

> * **GET** /api/v1/sale/vehicle/report/daily_report_list/vehicles **_Get vehicles._**

> * **POST** /api/v1/sale/vehicle/report/daily_report **_Daily report registration._**

> * **DELETE** /api/v1/sale/vehicle/report/daily_report/{vdaily} **_Delete daily report._**

> * **GET** /api/v1/sale/vehicle/report/daily_report/check_dep **_Check department._**

> * **GET** /api/v1/sale/vehicle/report/fuel_consumption **_Get fuel consumption information._**
</details>

<details><summary>### 7. Report Contruct Vehicle</summary>


> * **GET** /api/v1/constr/vehicle/report/entry_check/weeks

> * **GET** /api/v1/constr/vehicle/report/daily_report/get_staff_short **_Get staff list for select box in vehicle daily report._**

> * **GET** /api/v1/constr/vehicle/report/heavy_machines **_Get heavy machines._**

> * **GET** /api/v1/constr/vehicle/report/get_by_fields **_Get heavy machines by fields._**

> * **POST** /api/v1/constr/vehicle/report/heavy_machine_daily_report **_Store a new heavy equipment record._**


> * **PUT** /api/v1/constr/vehicle/report/heavy_machine_daily_report/{jukiDaily} **_Update a heavy equipment record._**


> * **DELETE** /api/v1/constr/vehicle/report/heavy_machine_daily_report/{jukiDaily} **_Delete a heavy equipment record._**


> * **GET** /api/v1/constr/vehicle/report/heavy_machine/months **_Get month list._**

> * **GET** /api/v1/constr/vehicle/report/heavy_machine/monthly_report **_Get monthly report list._**

> * **GET** /api/v1/constr/vehicle/report/heavy_equipment_management/{jukiOilchg} **_Get heavy equipment management._**

> * **POST** /api/v1/constr/vehicle/report/heavy_equipment_management/{jukiOilchg}/update_with_file **_Update heavy equipment management with file._**

> * **GET** /api/v1/constr/vehicle/report/schedule_and_daily_report/list **_Get list of regular reports._**

> * **GET** /api/v1/constr/vehicle/report/schedule_and_daily_report/vehicles **_Get list of vehicles._**

> * **GET** /api/v1/constr/vehicle/report/schedule_and_daily_report/last_meter **_Get last meter._**

> * **GET** /api/v1/constr/vehicle/report/schedule_and_daily_report/staff_list **_Get list of workers._**

> * **GET** /api/v1/constr/vehicle/report/schedule_and_daily_report/detail **_Get schedule report detail._**

> * **POST** /api/v1/constr/vehicle/report/schedule_and_daily_report **_Schedule report._**

> * **GET** /api/v1/constr/vehicle/report/vehicles **_Get listing vehicles._**

> * **GET** /api/v1/constr/vehicle/report/oil_change **_Get list vehicle oil change._**

> * **GET** /api/v1/constr/vehicle/report/heavy_machinery/maintenance_status **_Get heavy machinery maintenance status._**

> * **GET** /api/v1/constr/vehicle/report/heavy_machinery/maintenance_interval **_Get heavy machinery maintenance interval._**

> * **GET** /api/v1/constr/vehicle/report/entry_check

> * **POST** /api/v1/constr/vehicle/report/entry_check

> * **GET** /api/v1/constr/vehicle/report/check_list

> * **GET** /api/v1/constr/vehicle/report/daily_report/vehicles **_Get vehicles for daily report._**

> * **GET** /api/v1/constr/vehicle/report/daily_report/get_last_meter **_Get last meter._**

> * **GET** /api/v1/constr/vehicle/report/individual_management **_Get individual management info._**

> * **PUT** /api/v1/constr/vehicle/report/individual_management/{ventry} **_Update ventry fields._**

> * **GET** /api/v1/constr/vehicle/report/heavy_machine_daily_report/list **_Get heavy machine daily report list._**

> * **POST** /api/v1/constr/vehicle/report/heavy_machine_daily_report/maintenance_register **_Maintenance registration._**

> * **GET** /api/v1/constr/vehicle/report/daily_report_list **_Get daily report list._**

> * **POST** /api/v1/constr/vehicle/report/daily_report_list/entry **_Vehicle daily report registration process._**

> * **GET** /api/v1/constr/vehicle/report/daily_report_list/vehicles **_Get vehicles._**

> * **POST** /api/v1/constr/vehicle/report/daily_report **_Daily report registration._**

> * **DELETE** /api/v1/constr/vehicle/report/daily_report/{vdaily} **_Delete daily report._**

> * **GET** /api/v1/constr/vehicle/report/fuel_consumption **_Get fuel consumption information._**
</details>

<details><summary>### 8. Construct Report</summary>


> * **GET** /api/v1/constr/report/construct_negligence **_List construct negligence._**

> * **GET** /api/v1/constr/report/types/{special_type} **_Get construction report types._**

> * **POST** /api/v1/constr/report/worktime_construction/{report_type} **_Create a construct report._**


> * **GET** /api/v1/constr/report/worktime_construction/{wtconst} **_Show a construction report._**


> * **PUT** /api/v1/constr/report/worktime_construction/{wtconst} **_Update a construction report._**


> * **GET** /api/v1/constr/report/worktime_construction **_Get a construction report by staff, date and type._**

> * **GET** /api/v1/constr/report/destination_history **_Get destination history._**

> * **GET** /api/v1/constr/report/destination_history/staffs **_Get staffs for destination history._**

> * **GET** /api/v1/constr/report/monthly_worker_report/staffs **_Get staffs for monthly worker report._**

> * **GET** /api/v1/constr/report/vehicle_daily_report/operators **_Get the list of operators for vehicle daily report._**

> * **GET** /api/v1/constr/report/on_site_managers **_Get on site managers._**

> * **GET** /api/v1/constr/report/avg_site_end_time **_Get average site end time._**

> * **GET** /api/v1/constr/report/regular_report_workers **_Get regular report workers._**

> * **GET** /api/v1/constr/report/monthly_worker_report **_Get monthly worker report._**

> * **GET** /api/v1/constr/report/construct_schedule_history **_Get construction schedule history._**

> * **GET** /api/v1/constr/report/on_site_search **_On site search._**

> * **GET** /api/v1/constr/report/on_site **_Get on site._**

> * **POST** /api/v1/constr/report/on_site **_Store on site._**

> * **POST** /api/v1/constr/report/on_site/copy **_Copy site._**

> * **GET** /api/v1/constr/report/on_site/{siteConst} **_Show a on site._**

> * **PUT** /api/v1/constr/report/on_site/{siteConst} **_Update on site._**

> * **DELETE** /api/v1/constr/report/on_site/{siteConst} **_Remove on site._**

> * **PUT** /api/v1/constr/report/on_site/{siteConst}/change_ratio **_Change individual ratio._**

> * **GET** /api/v1/constr/report/staffs **_Get list staffs for construct report._**


> * **GET** /api/v1/constr/report/schedule_and_daily_report/list **_Get list of regular reports._**

> * **GET** /api/v1/constr/report/schedule_and_daily_report/vehicles **_Get list of vehicles._**

> * **GET** /api/v1/constr/report/schedule_and_daily_report/last_meter **_Get last meter._**

> * **GET** /api/v1/constr/report/schedule_and_daily_report/staff_list **_Get list of workers._**

> * **GET** /api/v1/constr/report/schedule_and_daily_report/detail **_Get schedule report detail._**

> * **POST** /api/v1/constr/report/schedule_and_daily_report **_Schedule report._**
</details>

<details><summary>### 9. Dashboard</summary>


> * **GET** /api/v1/dashboard/equipment_master **_Get list equipment master._**


> * **POST** /api/v1/dashboard/equipment_master **_Store new a equipment master._**


> * **GET** /api/v1/dashboard/equipment_master/{equipmentMaster} **_Get detail a equipment management._**


> * **PUT** /api/v1/dashboard/equipment_master/{equipmentMaster} **_Update a equipment master._**


> * **GET** /api/v1/dashboard/equipment_master/search **_Search list equipment by id._**


> * **GET** /api/v1/dashboard/file_version_control_system **_Get list file version control system._**


> * **GET** /api/v1/dashboard/file_version_control_system/detail **_Get list file version control system._**


> * **POST** /api/v1/dashboard/file_version_control_system/addgroup **_Store new a group._**


> * **POST** /api/v1/dashboard/file_version_control_system/addbunrui **_Store new a add bunrui._**


> * **GET** /api/v1/dashboard/file_version_control_system/bunrui/{fileSimulationGroup} **_Get detail a version control system._**


> * **PUT** /api/v1/dashboard/file_version_control_system/bunrui/{fileSimulationGroup} **_Update a version control system._**


> * **DELETE** /api/v1/dashboard/file_version_control_system/{fileSimulation} **_Delete a file version control system._**


> * **POST** /api/v1/dashboard/file_version_control_system/upload/file **_Upload file version control system file._**

> * **GET** /api/v1/dashboard/solar_simulator/shuushi_detail **_Get list metpvshuushi._**


> * **POST** /api/v1/dashboard/solar_simulator/shuushi_detail **_update a metpvshuushi._**


> * **GET** /api/v1/dashboard/solar_simulator/chikuden_form **_Get detail metpvchikuden._**


> * **POST** /api/v1/dashboard/solar_simulator/chikuden_form **_Store new a metpvproject._**


> * **PUT** /api/v1/dashboard/solar_simulator/chikuden_form/{metpvchikuden} **_Update a metpvproject._**


> * **GET** /api/v1/dashboard/solar_simulator/metpv_list **_Get list metpvlist._**


> * **PUT** /api/v1/dashboard/solar_simulator/metpv_list/label/{metpvproject} **_Update a label for metpvproject._**


> * **PUT** /api/v1/dashboard/solar_simulator/metpv_list/label2/{metpvproject} **_Update a label2 for metpvproject._**


> * **PUT** /api/v1/dashboard/solar_simulator/metpv_list/change_group/{metpvproject} **_Update a group for metpvproject._**


> * **POST** /api/v1/dashboard/solar_simulator/metpv_project **_Store new a metpvproject._**


> * **GET** /api/v1/dashboard/solar_simulator/metpv_project/{metpvproject} **_Get detail a office account._**


> * **PUT** /api/v1/dashboard/solar_simulator/metpv_project/{metpvproject} **_Update a metpvproject._**


> * **DELETE** /api/v1/dashboard/solar_simulator/metpv_project/{metpvproject} **_Delete a office account._**


> * **POST** /api/v1/dashboard/solar_simulator/metpv_project/copy **_upload file demand._**


> * **POST** /api/v1/dashboard/solar_simulator/metpv_project/upload **_upload file demand._**


> * **GET** /api/v1/dashboard/solar_simulator **_Get list solarsimulator._**


> * **POST** /api/v1/dashboard/solar_simulator **_Store a new metpvgroup._**


> * **GET** /api/v1/dashboard/solar_simulator/{metpvgroup} **_Get detail a metpvgroup data._**


> * **PUT** /api/v1/dashboard/solar_simulator/{metpvgroup} **_Update a metpvgroup._**


> * **DELETE** /api/v1/dashboard/solar_simulator/{metpvgroup} **_Delete a metpvgroup._**


> * **PUT** /api/v1/dashboard/solar_simulator/add_entryauth/{metpvgroup} **_add entry auth in metpvgroup._**


> * **GET** /api/v1/dashboard/customer_mngt_approval **_Get customer management approval._**

> * **GET** /api/v1/dashboard/sales_target_III-1 **_Get the sales target for dashboard._**


> * **GET** /api/v1/dashboard/monthly_contract_amount **_Retrieve and send the sales data for the current month._**


> * **GET** /api/v1/dashboard/completed_amount_of_month **_Retrieve and send the completed amount data for the current month._**


> * **GET** /api/v1/dashboard/completion_target_III-2 **_Get the completion target for dashboard._**


> * **GET** /api/v1/dashboard/vehicle_ranking **_Get vehicle ranking data for a specific month._**

> * **GET** /api/v1/dashboard/personal_ranking **_Get the personal ranking data for a specific month._**

> * **GET** /api/v1/dashboard/appointment_ranking **_Get the appointment ranking data for a specific month._**

> * **GET** /api/v1/dashboard/land_lease_ranking **_Get the land lease ranking data for a specific month._**

> * **GET** /api/v1/dashboard/monthly_sale_3_years **_Get the monthly sales data for the past three years._**


> * **GET** /api/v1/dashboard/notices **_Get the notices list for dashboard._**


> * **GET** /api/v1/dashboard/not_submitted_reports **_Get the employees list not submitted reports for dashboard._**


> * **GET** /api/v1/dashboard/vehicle_warning **_Get the vehicle warning list for dashboard._**


> * **GET** /api/v1/dashboard/list_connect_schedule **_Get the connection schedule list for dashboard._**


> * **POST** /api/v1/dashboard/comment_schedule **_Update comment on koujischedule table._**

> * **GET** /api/v1/dashboard/monthly_comple_amount_3_years **_Get the monthly completion amount for the past three years._**


> * **GET** /api/v1/dashboard/monthly_sale_comple_amount_this_year **_Retrieves the monthly sale completion amount for this year._**


> * **GET** /api/v1/dashboard/14_days_since_app_to_North_Elec **_Get alert 14 days since the application to North Electric._**


> * **GET** /api/v1/dashboard/latest_news **_Get latest news for dashboard._**


> * **GET** /api/v1/dashboard/search_projects **_Search project by keyword._**


> * **GET** /api/v1/dashboard/password_manager **_Get office account._**


> * **POST** /api/v1/dashboard/password_manager **_Store new a office account._**


> * **GET** /api/v1/dashboard/password_manager/{officeaccount} **_Get detail a office account._**


> * **PUT** /api/v1/dashboard/password_manager/{officeaccount} **_Update a office account._**


> * **DELETE** /api/v1/dashboard/password_manager/{officeaccount} **_Delete a office account._**


> * **GET** /api/v1/dashboard/password_manager/example **_Get list example password._**


> * **GET** /api/v1/dashboard/password_manager/review **_Get list review of staff._**


> * **GET** /api/v1/dashboard/password_manager/add_account **_Get list account and search._**


> * **POST** /api/v1/dashboard/password_manager/add_account **_Store a new account._**


> * **GET** /api/v1/dashboard/password_manager/add_account_detail **_Get information of account of staff._**

</details>

<details><summary>### 10. Dayoff</summary>


> * **GET** /api/v1/dayoff **_List dayoff._**

> * **POST** /api/v1/dayoff **_Store a new dayoff request._**


> * **GET** /api/v1/dayoff/detail **_Get detail of dayoff request._**


> * **GET** /api/v1/dayoff/month **_List dayoff by month._**


> * **POST** /api/v1/dayoff/batch_register **_Batch register dayoff._**


> * **GET** /api/v1/dayoff/waiting_for_approval **_List of paid dayoff waiting for approval._**


> * **POST** /api/v1/dayoff/approval **_Approval for list of paid dayoff._**


> * **GET** /api/v1/dayoff/types **_List dayoff type._**

> * **POST** /api/v1/dayoff/types **_Store a newly dayoff type._**

> * **GET** /api/v1/dayoff/types/{dayOffType2} **_Display dayoff type detail._**

> * **PUT** /api/v1/dayoff/types/{dayOffType2} **_Update the dayoff type._**

> * **DELETE** /api/v1/dayoff/types/{dayOffType2} **_Remove the dayoff type._**

> * **GET** /api/v1/fixed_overtime **_Get a list of fixed overtime._**

> * **POST** /api/v1/fixed_overtime **_Store a new fixed overtime._**
</details>

<details><summary>### 11. Holiday</summary>


> * **GET** /api/v1/holiday/public **_List public holiday._**
</details>

<details><summary>### 12. Infor Menu</summary>


> * **GET** /api/v1/infor_menu/const **_Get list const license._**

> * **POST** /api/v1/infor_menu/const **_Store a new const license._**


> * **GET** /api/v1/infor_menu/const/{const_license} **_Get detail a const license._**


> * **PUT** /api/v1/infor_menu/const/{const_license} **_Update a const license._**


> * **DELETE** /api/v1/infor_menu/const/{const_license} **_Delete a const license._**


> * **GET** /api/v1/infor_menu/expense_list **_Get list expense data._**


> * **POST** /api/v1/infor_menu/expense_data **_Store new a expense data._**


> * **GET** /api/v1/infor_menu/expense_data/{expense_data} **_Get detail a expense data._**


> * **PUT** /api/v1/infor_menu/expense_data/{expense_data} **_Update a expense data._**


> * **DELETE** /api/v1/infor_menu/expense_data/{expense_data} **_Delete a expense data._**


> * **GET** /api/v1/infor_menu/expdef_list **_Get list expense define._**


> * **POST** /api/v1/infor_menu/expdef_list **_Store new a expense define._**


> * **GET** /api/v1/infor_menu/expdef_list/{expense_define} **_Get detail a expense define._**


> * **PUT** /api/v1/infor_menu/expdef_list/{expense_define} **_Update a expense define._**


> * **DELETE** /api/v1/infor_menu/expdef_list/{expense_define} **_Delete a expense define._**


> * **GET** /api/v1/infor_menu/list_company_mobile_mail **_Get list m phone._**


> * **POST** /api/v1/infor_menu/list_company_mobile_mail/excel **_Export to excel data list m phone._**


> * **GET** /api/v1/infor_menu/list_office **_Get list office._**


> * **GET** /api/v1/infor_menu/inventory_management **_Get list inventory._**


> * **POST** /api/v1/infor_menu/inventory_management **_Store new a inventory._**


> * **GET** /api/v1/infor_menu/inventory_management/{stockmaster} **_Get detail a inventory._**


> * **PUT** /api/v1/infor_menu/inventory_management/{stockmaster} **_Update a stockmaster._**


> * **GET** /api/v1/infor_menu/inventory_management/history/{stockhistory} **_Get list stockhistory._**


> * **POST** /api/v1/infor_menu/inventory_management/upload **_upload stock image._**


> * **DELETE** /api/v1/infor_menu/inventory_management/image/{stockimg} **_Delete a stockimg._**


> * **GET** /api/v1/infor_menu/license_view **_Get list view license._**


> * **POST** /api/v1/infor_menu/license **_Store a new license._**


> * **POST** /api/v1/infor_menu/license/position **_Update position an license._**


> * **POST** /api/v1/infor_menu/license/ishp/{license_master} **_Update a ishp of license._**


> * **POST** /api/v1/infor_menu/license/yuukouflag/{license_master} **_Update a yuukouflag of license._**


> * **DELETE** /api/v1/infor_menu/license/{license_master} **_Delete a license._**


> * **GET** /api/v1/infor_menu/disposal_registration **_Get list apology._**

> * **POST** /api/v1/infor_menu/disposal_registration **_Store a new apology._**


> * **GET** /api/v1/infor_menu/disposal_registration/{apology} **_Get detail a apology._**


> * **PUT** /api/v1/infor_menu/disposal_registration/{apology} **_Update a apology._**


> * **DELETE** /api/v1/infor_menu/disposal_registration/{apology} **_Delete a apology._**


> * **GET** /api/v1/infor_menu/list_staff **_Get list staff._**


> * **GET** /api/v1/infor_menu/list_staff/search **_Search list staff._**


> * **GET** /api/v1/infor_menu/staff/{staff} **_Get detail a staff._**


> * **PUT** /api/v1/infor_menu/staff/{staff} **_Update a staff._**


> * **POST** /api/v1/infor_menu/staff **_Store a staff._**


> * **POST** /api/v1/infor_menu/list_staff/show_export_excel **_Export to excel data list staff show._**


> * **POST** /api/v1/infor_menu/list_staff/export_csv **_Export to csv data list staff._**


> * **POST** /api/v1/infor_menu/list_staff/export_excel **_Export to excel data list staff._**


> * **POST** /api/v1/infor_menu/list_staff/retire_export_excel **_Export to excel data list staff retire._**


> * **GET** /api/v1/infor_menu/order_bcard **_Get list order bcard._**


> * **POST** /api/v1/infor_menu/order_bcard **_Store a new order bcard._**


> * **GET** /api/v1/infor_menu/order_bcard/{order_bcard} **_Get detail a order bcard._**


> * **PUT** /api/v1/infor_menu/order_bcard/{order_bcard} **_Update a order bcard._**


> * **DELETE** /api/v1/infor_menu/order_bcard/{order_bcard} **_Delete a order bcard._**


> * **GET** /api/v1/infor_menu/seating_chart **_Get list seating chart._**


> * **GET** /api/v1/infor_menu/tire_price **_Get list tire price._**

> * **POST** /api/v1/infor_menu/tire_price **_Store a new tire price._**


> * **GET** /api/v1/infor_menu/tire_price/{tire_price} **_Get detail a tire price._**


> * **PUT** /api/v1/infor_menu/tire_price/{tire_price} **_Update a tire price._**


> * **DELETE** /api/v1/infor_menu/tire_price/{tire_price} **_Delete a tire price._**


> * **GET** /api/v1/infor_menu/tire_shop **_Get list tire shop._**

> * **POST** /api/v1/infor_menu/tire_shop **_Store a new tire shop._**


> * **GET** /api/v1/infor_menu/tire_shop/{tire_shop} **_Get detail a tire shop._**


> * **PUT** /api/v1/infor_menu/tire_shop/{tire_shop} **_Update a tire shop._**


> * **DELETE** /api/v1/infor_menu/tire_shop/{tire_shop} **_Delete a tire shop._**


> * **DELETE** /api/v1/map/posting/{posting} **_Delete a posting._**

</details>

<details><summary>### 13. Map</summary>


> * **GET** /api/v1/map/followup **_Get list followup._**


> * **GET** /api/v1/map/followup/{followup} **_Get detail a follow up._**


> * **PUT** /api/v1/map/followup/{followup} **_Update a follow up._**


> * **POST** /api/v1/map/followup_history **_Store new a followup history._**


> * **GET** /api/v1/map/followup_history/{followup_history} **_Get detail a followup history._**


> * **PUT** /api/v1/map/followup_history/{followup_history} **_Update a followup history._**


> * **GET** /api/v1/map/posting **_Get list posting._**


> * **POST** /api/v1/map/posting **_Store new a posting._**


> * **GET** /api/v1/map/log **_Get list log posting and follow up._**


> * **POST** /api/v1/map/posting_default **_Store new a posting default._**


> * **GET** /api/v1/map/posting/{posting} **_Get detail a posting._**


> * **PUT** /api/v1/map/posting/{posting} **_Update a posting._**


> * **POST** /api/v1/map/posting/export **_Export to excel data posting and follow up._**


> * **POST** /api/v1/map/posting/import **_Import data excel to table posting and follow up._**


> * **POST** /api/v1/map/posting/export_xml **_Export to xml data posting and follow up._**


> * **POST** /api/v1/map/posting/import_xml **_Import data XML to table posting and follow up._**

</details>

<details><summary>### 14. No Code [New]</summary>


> * **GET** /api/v1/no_code/app **_Get applications list._**


> * **POST** /api/v1/no_code/app **_Store a new application._**


> * **GET** /api/v1/no_code/app/{app} **_Get a application info._**


> * **PUT** /api/v1/no_code/app/{app} **_Update a application._**


> * **DELETE** /api/v1/no_code/app/{app} **_Delete a application._**


> * **POST** /api/v1/no_code/app/{app}/publish **_Publish a application._**


> * **POST** /api/v1/no_code/app/{app}/discard_changes **_Discard changes a application._**


> * **GET** /api/v1/no_code/app/{app}/form **_Get application components list._**


> * **POST** /api/v1/no_code/app/{app}/form **_Store/ update components for application._**


> * **GET** /api/v1/no_code/app/{app}/form/{form} **_Get a application component info._**


> * **DELETE** /api/v1/no_code/app/{app}/form/{appComponent} **_Delete a component for application._**


> * **GET** /api/v1/no_code/app/{app}/form/field_code **_Check field code._**


> * **GET** /api/v1/no_code/app/{app}/view **_Get application views list._**

</details>

<details><summary>### 15. No Code [New][Master Data]</summary>


> * **GET** /api/v1/no_code/components **_Get master components list._**

</details>

<details><summary>### 16. No Code</summary>


> * **GET** /api/v1/no_code_old/column/form **_Get list form._**


> * **GET** /api/v1/no_code_old/column/{table} **_Get all column of table._**


> * **POST** /api/v1/no_code_old/column/{table} **_Create an column._**


> * **GET** /api/v1/no_code_old/column/{table}/{column} **_Get column info of table._**


> * **PUT** /api/v1/no_code_old/column/{table}/{column} **_Update an column._**


> * **DELETE** /api/v1/no_code_old/column/{table}/{column} **_Delete a column._**


> * **POST** /api/v1/no_code_old/column/{table}/position **_Update position an column._**


> * **GET** /api/v1/no_code_old/menu/setting **_Get list side menu setting._**


> * **POST** /api/v1/no_code_old/menu/setting **_Store a new table setting._**


> * **GET** /api/v1/no_code_old/menu/setting/{sidemenu} **_Get side menu detail._**

> * **PUT** /api/v1/no_code_old/menu/setting/{sidemenu} **_Update a table setting._**


> * **DELETE** /api/v1/menu/setting/{sidemenu} **_Delete a side menu._**


> * **GET** /api/v1/no_code_old/menu/setting/is_print **_Get list name in table side menu._**


> * **POST** /api/v1/no_code_old/menu/setting/excel **_Export to excel data table side menu._**


> * **POST** /api/v1/no_code_old/menu/setting/import/excel **_Import data excel to table side menu._**


> * **POST** /api/v1/no_code_old/menu/setting/column_print/excel **_Export to excel data column print._**


> * **GET** /api/v1/no_code_old/table **_Get table list._**


> * **POST** /api/v1/no_code_old/table **_Store a new table._**


> * **GET** /api/v1/no_code_old/table/{table} **_Get a table info._**


> * **PUT** /api/v1/no_code_old/table/{table} **_Update a table._**


> * **GET** /api/v1/no_code_old/table_view/{table}/view **_Get table view data by tableId._**


> * **GET** /api/v1/no_code_old/table_view/{table}/{recordId} **_Get a record info on the table._**


> * **PUT** /api/v1/no_code_old/table_view/{table}/{recordId} **_Update data a record on the table._**


> * **POST** /api/v1/no_code_old/table_view/{table}/{recordId} **_Create new a record on the (parent/ children) table._**


> * **DELETE** /api/v1/no_code_old/table_view/{table}/{recordId} **_Delete a record on the children table._**


> * **POST** /api/v1/no_code_old/table_view/{table}/{recordId}/upload **_Upload file & create new record._**


> * **PUT** /api/v1/no_code_old/table_view/{table}/{recordId}/color **_Update row color._**


> * **POST** /api/v1/no_code_old/table_view/{table}/excel **_Export to excel data table view._**


> * **GET** /api/v1/no_code_old/table_view/{table}/filegroup **_Get file group info for children table file._**


> * **PUT** /api/v1/no_code_old/table_view/{table}/filegroup **_Update file group info for children table file._**


> * **PUT** /api/v1/no_code_old/table_view/{table}/{recordId}/filegroup **_Update set file group for record of children table file._**


> * **GET** /files **_Get URL for Viewer/ Download a file._**


> * **GET** /api/v1/no_code_old/quicksearch **_Quick Search, page /view/._**

> * **GET** /api/v1/no_code_old/table_view/{table}/{recordId}/revisions **_Get list history/ revisions of record._**

</details>

<details><summary>### 17. Sale Const</summary>


> * **GET** /api/v1/sale/const/calendars/events **_Get events._**

> * **POST** /api/v1/sale/const/calendars/events **_Create a new event._**

> * **GET** /api/v1/sale/const/calendars/configs **_Get calendar config._**

> * **GET** /api/v1/sale/const/calendars/team_name **_Get team name._**

> * **POST** /api/v1/sale/const/calendars/event_details **_Create a new event detail._**

> * **PUT** /api/v1/sale/const/calendars/events/{scheduleId} **_Update event._**

> * **DELETE** /api/v1/sale/const/calendars/events/{scheduleId} **_Delete an event._**

> * **PUT** /api/v1/sale/const/calendars/event_details/{scheduleId} **_Update an event detail._**

> * **GET** /api/v1/sale/const/calendar_search **_Calendar search._**

> * **GET** /api/v1/sale/const/calendar_search/staffs **_Get list staff._**

> * **GET** /api/v1/sale/const/project_mng **_Get list project._**

> * **POST** /api/v1/sale/const/project_mng **_Create a new project._**

> * **GET** /api/v1/sale/const/project_mng/staffs **_Get list staff._**

> * **GET** /api/v1/sale/const/project_mng/{gcGroup} **_Get project detail._**

> * **PUT** /api/v1/sale/const/project_mng/{gcGroup} **_Update a project._**

> * **GET** /api/v1/sale/const/list_satff **_Get list staff._**


> * **GET** /api/v1/sale/const/list_keiyaku **_Get list keiyaku._**

> * **GET** /api/v1/sale/const/list_outst_const **_Get list outst const._**


> * **POST** /api/v1/sale/const/list_outst_const/create **_Store a new list outst const._**


> * **PUT** /api/v1/sale/const/list_outst_const/{recordId} **_Update an existing list outst const record._**


> * **DELETE** /api/v1/sale/const/list_outst_const/{recordId} **_Delete a record of list outst const._**


> * **GET** /api/v1/sale/const/list_compl_const **_Get achievement statistics (Individual/ Total) list._**


> * **POST** /api/v1/sale/const/list_compl_const/kanko/create **_Store a new kanko._**


> * **PUT** /api/v1/sale/const/list_compl_const/kanko/{recordId} **_Update an existing list kanko record._**


> * **DELETE** /api/v1/sale/const/list_compl_const/kanko/{recordID} **_Delete a kanko._**


> * **POST** /api/v1/sale/const/list_compl_const/kanko_yotei/create **_Store a new kanko yotei._**


> * **PUT** /api/v1/sale/const/list_compl_const/kanko_yotei/{recordId} **_Update an existing list kanko yotei record._**


> * **GET** /api/v1/sale/const/list_const_incidents **_Get list incident._**


> * **GET** /api/v1/sale/const/list_const_incidents/detail **_Get incident detail._**

> * **POST** /api/v1/sale/const/list_const_incidents/create **_Store a new Koujimis._**


> * **PUT** /api/v1/sale/const/list_const_incidents/{recordId} **_Update an existing list Koujimis._**


> * **DELETE** /api/v1/sale/const/list_const_incidents/{recordID} **_Delete a Koujimis._**


> * **GET** /api/v1/sale/const/connect_schedule_hp_up_check **_Get connect_schedule_hp_up_check._**


> * **GET** /api/v1/sale/const/schedule_chart **_Get schedule_chart._**


> * **POST** /api/v1/sale/const/extra_update **_Update kouteiextra._**


> * **POST** /api/v1/sale/const/task_update **_Update kouteitask._**


> * **DELETE** /api/v1/sale/const/delete_task **_Delete kouteitask._**

</details>

<details><summary>### 18. Sale Management</summary>


> * **GET** /api/v1/sale/mgnt/monthly_sales **_Get Sale graph Overall (By Region) of monthly sales._**

> * **GET** /api/v1/sale/mgnt/monthly_sales_ms **_Get Sale graph Overall (By Region) of monthly sales (MS)._**

> * **GET** /api/v1/sale/mgnt/annual_sales **_Get Sale graph Overall (By Region) of annual sales._**

> * **GET** /api/v1/sale/mgnt/monthly_sales_by_product **_Get Sale graph Overall (By Product) of monthly sales._**

> * **GET** /api/v1/sale/mgnt/monthly_sales_method **_Get Sale graph Overall (Sales Method) of monthly sales._**

> * **GET** /api/v1/sale/mgnt/monthly_annual_gross_profit **_Get Sale graph Overall (By Product) of Annual Gross Profit._**

> * **GET** /api/v1/sale/mgnt/monthly_annual_gross_profit_method **_Get Sale graph Overall (Sales Method) of Annual Gross Profit Method._**

> * **GET** /api/v1/sale/mgnt/monthly_sales_customer **_Get Sale graph Overall (customer situation) of monthly sales._**

> * **GET** /api/v1/sale/mgnt/monthly_sales_customer_gross_profit **_Get Sale graph Overall (customer situation) of Annual Gross Profit Customer._**

> * **GET** /api/v1/sale/mgnt/monthly_sales_payment **_Get Sale graph Overall (payment method) of monthly sales payment._**

> * **GET** /api/v1/sale/mgnt/monthly_sales_staff **_Get Sale graph by sales staff of monthly sales staff._**

> * **GET** /api/v1/sale/mgnt/monthly_gross_profit_rate **_Get Sale graph by sales staff of gross profit rate._**

> * **GET** /api/v1/sale/mgnt/monthly_sales_three_years **_Get Sale graph total sales._**


> * **GET** /api/v1/sale/mgnt/achievement **_Get achievement statistics (Individual/ Total) list._**


> * **POST** /api/v1/sale/mgnt/achievement **_Store a new achievement record._**


> * **GET** /api/v1/sale/mgnt/achievement/{staff}/{date} **_Get a achievement record._**


> * **PUT** /api/v1/sale/mgnt/achievement/{staff}/{date} **_Update a achievement record._**


> * **DELETE** /api/v1/sale/mgnt/achievement/{staff}/{date} **_Delete a achievement record._**


> * **GET** /api/v1/sale/mgnt/group/{group} **_Get group list._**


> * **GET** /api/v1/sale/mgnt/group/{group}/columns **_Get group columns list._**


> * **GET** /api/v1/sale/mgnt/group/{group}/{recordId} **_Get a record of group._**


> * **PUT** /api/v1/sale/mgnt/group/{group}/{recordId} **_Update a record of group._**


> * **POST** /api/v1/sale/mgnt/group/{group}/{recordId} **_Store a record of group._**


> * **DELETE** /api/v1/sale/mgnt/group/{group}/{recordId} **_Delete a record of group._**


> * **GET** /api/v1/sale/mgnt/mapcity **_Get map city setting information list._**


> * **PUT** /api/v1/sale/mgnt/mapcity/{mapCity} **_Update a map city record._**


> * **GET** /api/v1/sale/mgnt/store_visitor **_Get number store visitors list._**


> * **GET** /api/v1/sale/mgnt/store_visitor/{storeId}/{date} **_Get a details visitor by storeId & date._**


> * **PUT** /api/v1/sale/mgnt/store_visitor/{storeId}/{date} **_Update a store visitor record._**


> * **POST** /api/v1/sale/mgnt/store_visitor/{storeId}/{date} **_Store a new store visitor record._**


> * **GET** /api/v1/sale/mgnt/querytbl/{tableId} **_Retrieves the data of tableId._**


> * **GET** /api/v1/sale/mgnt/customer_surveys **_Get customer survey lists._**


> * **GET** /api/v1/sale/mgnt/meeting_materials **_Get meeting material lists._**


> * **GET** /api/v1/sale/mgnt/meeting_materials/sales_contract **_Get meeting material sales_contract lists/ by staff._**


> * **GET** /api/v1/sale/mgnt/annual_sales_by_staff **_Get annual sales by staff._**


> * **GET** /api/v1/sale/mgnt/contracts_by_staff **_Get list contacts by staff._**


> * **GET** /api/v1/sale/mgnt/contracts_detail **_Get list contacts detail._**


> * **GET** /api/v1/sale/mgnt/subsidy_information **_Get subsidy information list._**


> * **GET** /api/v1/sale/mgnt/subsidy_information/{subsidy} **_Get a subsidy record._**


> * **PUT** /api/v1/sale/mgnt/subsidy_information/{subsidy} **_Update a subsidy record._**


> * **GET** /api/v1/sale/mgnt/sales_target **_Get sales target list._**


> * **POST** /api/v1/sale/mgnt/sales_target **_Store a new sales target record._**


> * **GET** /api/v1/sale/mgnt/sales_target/show **_Get a sales target record._**


> * **PUT** /api/v1/sale/mgnt/sales_target/{tgSales} **_Update a sales target record._**


> * **DELETE** /api/v1/sale/mgnt/sales_target/{tgSales} **_Delete the specified sales target with type a record._**


> * **GET** /api/v1/sale/mgnt/posting **_Get posting list._**


> * **POST** /api/v1/sale/mgnt/posting **_Store a new posting record._**

</details>

<details><summary>### 19. Sale Report</summary>


> * **GET** /api/v1/sale/report/contract **_Get contract reports list._**


> * **POST** /api/v1/sale/report/contract **_Store a new contract report record._**


> * **GET** /api/v1/sale/report/contract/{annaclo} **_Get a contract report record._**


> * **PUT** /api/v1/sale/report/contract/{annaclo} **_Update a contract report record._**


> * **DELETE** /api/v1/sale/report/contract/{annaclo} **_Delete a contract report record._**


> * **GET** /api/v1/sale/report/operation_statistics **_Retrieve sales operation statistics._**


> * **GET** /api/v1/sale/report/individual_sales_results **_Retrieve Operation statistics > Individual sales results._**


> * **POST** /api/v1/sale/report/departure **_Store a new departure record._**


> * **PUT** /api/v1/sale/report/departure/{periodic} **_Update an existing departure record._**


> * **GET** /api/v1/sale/report/followup **_Get follow up list._**


> * **POST** /api/v1/sale/report/followup **_Store a new followup record._**


> * **GET** /api/v1/sale/report/followup/{followUp} **_Get a followup record._**


> * **PUT** /api/v1/sale/report/followup/{followUp} **_Update a followup record._**


> * **DELETE** /api/v1/sale/report/followup/{followUp} **_Delete the specified followup with type a record._**


> * **POST** /api/v1/sale/report/interim **_Store a new interim report record._**


> * **PUT** /api/v1/sale/report/interim/{periodic} **_Update an existing interim record._**


> * **GET** /api/v1/sale/report/land_contract **_Get land contract list._**


> * **POST** /api/v1/sale/report/land_contract **_Store a new land contract record._**


> * **GET** /api/v1/sale/report/land_contract/{annacloTochi} **_Get a land contract record._**


> * **PUT** /api/v1/sale/report/land_contract/{annacloTochi} **_Update a land contract record._**


> * **DELETE** /api/v1/sale/report/land_contract/{annacloTochi} **_Delete a land contract record._**


> * **GET** /api/v1/sale/report/periodic **_Get report periodic list._**


> * **GET** /api/v1/sale/report/periodic_by_month **_Get report periodic list by month._**


> * **GET** /api/v1/sale/report/periodic/{periodic} **_Get periodic entry by id._**


> * **DELETE** /api/v1/sale/report/periodic/{periodic} **_Delete the specified periodic with type a record._**


> * **GET** /api/v1/sale/report/periodic_by_staff **_Get periodic entries by staff._**


> * **POST** /api/v1/sale/report/periodic/{periodic}/send_mail_to_reporter **_Send mail to reporter._**


> * **GET** /api/v1/sale/report/last_periodic **_Get last periodic._**


> * **GET** /api/v1/sale/report/return_work **_Get current report on return to work._**


> * **POST** /api/v1/sale/report/return_work **_Store a new return to work record._**


> * **PUT** /api/v1/sale/report/return_work/{periodic} **_Update an return to work record._**


> * **POST** /api/v1/sale/report/sales_end **_Store a new sales end record._**


> * **PUT** /api/v1/sale/report/sales_end/{periodic} **_Update an existing sales end record._**


> * **POST** /api/v1/sale/report/sales_start **_Store a new sales start record._**


> * **GET** /api/v1/sale/report/sales_trip **_Get sales trip list._**


> * **POST** /api/v1/sale/report/sales_trip **_Store a new sales trip record._**


> * **GET** /api/v1/sale/report/sales_trip/{salesTrip} **_Get a land contract record._**


> * **PUT** /api/v1/sale/report/sales_trip/{salesTrip} **_Update a sales trip record._**


> * **DELETE** /api/v1/sale/report/sales_trip/{salesTrip} **_Delete a sales trip record._**

</details>

<details><summary>### 20. Security</summary>


> * **GET** /api/v1/security/home **_Security portal._**
</details>

<details><summary>### 21. Vehicle Alarm</summary>


> * **GET** /api/v1/vehicle/alarm/inspection/staffs **_Vehicle inspection - Staffs list._**

> * **GET** /api/v1/vehicle/alarm/safe_driving_manager **_Get vehicle safe driving manager list._**

> * **POST** /api/v1/vehicle/alarm/safe_driving_manager **_Create a new safe driving manager record._**

> * **GET** /api/v1/vehicle/alarm/safe_driving_manager/{vSafeDrivingManager} **_Get vehicle safe driving manager detail._**

> * **POST** /api/v1/vehicle/alarm/safe_driving_manager/{vSafeDrivingManager} **_Update an existing safe driving manager record._**


> * **DELETE** /api/v1/vehicle/alarm/safe_driving_manager/{vSafeDrivingManager} **_Delete safe driving manager record._**

> * **GET** /api/v1/vehicle/alarm/safe_driving_manager/staffs **_Get staffs for safe driving manager._**

> * **GET** /api/v1/vehicle/alarm/inspection/status **_Vehicle inspection - status._**

> * **POST** /api/v1/vehicle/alarm/inspection/{vInspection}/reservation **_Vehicle inspection - Reservation._**

> * **POST** /api/v1/vehicle/alarm/inspection/{vInspection}/receive_stock **_Vehicle inspection - Receive Stock._**

> * **POST** /api/v1/vehicle/alarm/inspection/{vInspection}/mark_completion **_Vehicle inspection - completion awaiting._**

> * **POST** /api/v1/vehicle/alarm/inspection/{vInspection}/completion_verification **_Vehicle inspection - completion verification._**

> * **POST** /api/v1/vehicle/alarm/oil_element **_Create a new vehicle oil element record._**

> * **GET** /api/v1/vehicle/alarm/oil_element/{vOilElement} **_Get vehicle oil element detail._**

> * **PUT** /api/v1/vehicle/alarm/oil_element/{vOilElement} **_Update a vehicle oil element record._**


> * **DELETE** /api/v1/vehicle/alarm/oil_element/{vOilElement} **_Remove the specified vehicle oil element record from storage._**


> * **GET** /api/v1/vehicle/alarm/oil_element/vehicles **_Get list vehicle._**

> * **GET** /api/v1/vehicle/alarm/oil_element/previous_change **_Retrieve previous change for the vehicle._**

> * **POST** /api/v1/vehicle/alarm/refuel **_Create a new vehicle refuel record._**

> * **GET** /api/v1/vehicle/alarm/refuel/{vgus} **_Get vehicle refuel detail._**

> * **PUT** /api/v1/vehicle/alarm/refuel/{vgus} **_Update a vehicle refuel record._**


> * **GET** /api/v1/vehicle/alarm/refuel/vehicles **_Get list vehicle._**

> * **GET** /api/v1/vehicle/alarm/refuel/calculate_refueling_distance **_Calculate refueling distance._**

> * **POST** /api/v1/vehicle/alarm/repair **_Create a new vehicle repair record._**

> * **GET** /api/v1/vehicle/alarm/repair/{vstayout} **_Get vehicle repair detail._**

> * **POST** /api/v1/vehicle/alarm/repair/{vstayout} **_Update a vehicle repair record._**


> * **DELETE** /api/v1/vehicle/alarm/repair/{vstayout} **_Remove the specified vehicle repair record from storage._**


> * **GET** /api/v1/vehicle/alarm/repair/vehicles **_Get list vehicle._**
</details>

<details><summary>### 22. default</summary>


> * **GET** /api/v1/tenant/check **_Check tenant Status._**
</details>

<details><summary>### 23. User</summary>


> * **GET** /api/v1/user/two_factor_authentication/setting **_Get current setting 2FA of user._**


> * **POST** /api/v1/user/two_factor_authentication/sendVerifyCode **_Send verify code to email for enable 2FA._**


> * **POST** /api/v1/user/two_factor_authentication/confirmVerifyCode **_Confirm verify code for enable 2FA._**


> * **GET** /api/v1/user/two_factor_authentication/getSetupKeyWithQRCode **_Get setup key & qr code SVG for enable 2FA._**


> * **POST** /api/v1/user/two_factor_authentication/confirmCode **_Confirm code for enable 2FA._**


> * **DELETE** /api/v1/user/two_factor_authentication/disable **_Disable 2FA for user._**


> * **GET** /api/v1/user/profile **_Get the user's profile information._**


> * **GET** /api/v1/user/permissions **_Get the roles and permissions for the authenticated user._**

</details>

<details><summary>### 24. User Management</summary>


> * **PUT** /api/v1/user/permissions **_Update user-permission records._**


> * **GET** /api/v1/user_management/groups **_Get groups list._**


> * **POST** /api/v1/user_management/groups **_Store a new group record._**


> * **GET** /api/v1/user_management/groups/{group} **_Get a group info._**


> * **PUT** /api/v1/user_management/groups/{group} **_Update a group record._**


> * **DELETE** /api/v1/user_management/groups/{group} **_Delete a group record._**


> * **GET** /api/v1/user_management **_Get list user management._**

</details>

<details><summary>### 25. Equipment</summary>


> * **GET** /api/v1/equipments/name_group **_Get equipment name group._**

> * **POST** /api/v1/equipments **_Create a new equipment._**

> * **GET** /api/v1/equipments/{equipment} **_Get the specified equipment master._**

> * **PUT** /api/v1/equipments/{equipment} **_Update the specified equipment master._**

> * **GET** /api/v1/equipment_master **_Get equipment master list._**

> * **POST** /api/v1/equipment_master **_Store a new equipment master record._**

> * **GET** /api/v1/equipment_master/{equipmentMaster} **_Get a equipment master record._**

> * **PUT** /api/v1/equipment_master/{equipmentMaster} **_Update a equipment master record._**

> * **DELETE** /api/v1/equipment_master/{equipmentMaster} **_Delete a equipment master record._**

> * **GET** /api/v1/equipment_master/{equipmentMaster}/histories **_Get equipment histories._**

> * **PUT** /api/v1/equipment_master/{equipmentMaster}/disposal_date **_Update disposal date._**

> * **GET** /api/v1/equipment_master/{equipmentMaster}/location_histories **_Get location histories._**

> * **GET** /api/v1/equipment_master/select_list **_Get select list for move location of equipment master._**

> * **POST** /api/v1/equipment_master/{equipmentMaster}/move_location **_Move location._**
</details>

<details><summary>### 26. Vehicle Schedule Report</summary>


> * **GET** /api/v1/vehicle_schedule/report/vehicles **_Get vehicles for departure / arrival report._**

> * **GET** /api/v1/vehicle_schedule/report/get_last_meter **_Get last meter._**

> * **GET** /api/v1/vehicle_schedule/report/previous **_Get departure previous report._**

> * **POST** /api/v1/vehicle_schedule/report/departure **_Create a new vehicle departure report record._**

> * **PUT** /api/v1/vehicle_schedule/report/departure/{vdaily} **_Update vehicle departure report._**

> * **PUT** /api/v1/vehicle_schedule/report/arrival/{vdaily} **_Vehicle arrival report._**
