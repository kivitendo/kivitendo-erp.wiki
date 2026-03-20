Siehe: https://github.com/kivitendo/kivitendo-erp/pull/669#issuecomment-3602211532

`$ grep -r "<h1>\[%" |sort`
```
cem *    admin/adminlogin.html:  <h1>[% LxERP.t8('kivitendo v#1 administration', version) %]</h1>
cem *    admin/dbadmin.html:<h1>[% LxERP.t8("Database login (#1)", title) %]</h1>
cem DONE am/add_unit.html:<h1>[% 'Add unit' | $T8 %]</h1>
cem DONE am/edit_tax.html:<h1>[% 'Tax-O-Matic' | $T8 %] [% title %]</h1>
cem DONE am/edit_warehouse.html:<h1>[% IF id %][% 'Edit Warehouse' | $T8 %][% ELSE %][% 'Add Warehouse' | $T8 %][% END %]</h1>
cem DONE bank_transactions/search.html:<h1>[% 'Search bank transactions' | $T8 %]</h1>
cem DONE bp/search.html:<h1>[% 'Print' | $T8 %] [% label.$type.title %]</h1>
cem DONE chart/report_configuration_overview.html:<h1>[% LxERP.t8("Chart configuration overview regarding reports") %]</h1>
cem DONE common/search_history.html:<h1>[% 'history search engine' | $T8 %]</h1>
cem DONE cp/form_header.html:<h1>[% is_receipt ? LxERP.t8('Receipt') : LxERP.t8('Payment') %]</h1>
cem DONE ct/search_contact.html:<h1>[% 'Contacts' | $T8 %]</h1>
cem DONE custom_data_export_designer/edit.html:<h1>[% FORM.title %] — [% LxERP.t8("Step #1/#2", 1, 2) %] — [% LxERP.t8("Basic Data") %]</h1>
cem DONE custom_data_export_designer/edit_parameters.html:<h1>[% FORM.title %] — [% LxERP.t8("Step #1/#2", 2, 2) %] — [% LxERP.t8("Query parameters") %]</h1>
cem DONE customer_vendor/form.html:<h1>[% FORM.title %] [% IF SELF.cv.id %] - [% HTML.escape(SELF.cv.displayable_name) %][% END %]</h1>
cem DONE datev/export_bewegungsdaten.html:<h1>[% 'DATEV - Export Assistent' | $T8 %]</h1>
cem DONE datev/export.html:<h1>[% 'DATEV - Export Assistent' | $T8 %]</h1>
cem DONE dbupgrade/acc_trans_constraints.html:<h1>[% 'Invalid transactions' | $T8 %]</h1>
cem DONE dbupgrade/add_file_version_form.html:  <h1>[% 'Missing Files' | $T8 %]</h1>
cem DONE dbupgrade/auth/clients.html:<h1>[% LxERP.t8("Introduction of clients") %]</h1>
cem DONE dbupgrade/auth/clients_webdav.html:<h1>[% LxERP.t8("Introduction of clients") %] -- [% LxERP.t8("Handling of WebDAV") %]</h1>
cem DONE dbupgrade/contacts_convert_cp_birthday_to_date_form.html:<h1>[% LxERP.t8('Conversion of "birthday" contact person attribute') %]</h1>
cem DONE dbupgrade/cp_greeting_update_form.html:<h1>[% 'cp_greeting to cp_gender migration' | $T8 %]</h1>
cem DONE dbupgrade/default_bin_parts.html:<h1>[% '<b>Default Bins Migration !READ CAREFULLY!</b>' | $T8 %]</h1>
cem DONE dbupgrade/default_bin_parts_no_warehouse.html:<h1>[% '<b>Default Bins Migration !READ CAREFULLY!</b>' | $T8 %]</h1>
cem DONE dbupgrade/erzeugnisnummern.html:<h1>[% 'Double partnumbers' | $T8 %]</h1>
cem DONE dbupgrade/header.html:<h1>[% 'Dataset upgrade' | $T8 %] ([% HTML.escape(dbname) %])</h1>
cem DONE dbupgrade/no_default_currency.html:<h1>[% 'No default currency' | $T8 %]</h1>
cem DONE dbupgrade/orphaned_currencies.html:<h1>[% 'Orphaned currencies' | $T8 %]</h1>
cem DONE dbupgrade/show_partlist.html:<h1>[% 'Show parts' | $T8 %]</h1>
cem DONE dbupgrade/SKR04_3804_already_exists.html:<h1>[% 'Update SKR04: new tax account 3804 (19%)' | $T8 %]</h1>
cem DONE dbupgrade/SKR04_3804_update.html:<h1>[% 'Update SKR04: new tax account 3804 (19%)' | $T8 %]</h1>
cem DONE dbupgrade/steuerfilterung.html:<h1>[% 'New filter for tax accounts' | $T8 %]</h1>
cem DONE dbupgrade/tax_constraints.html:<h1>[% 'Inconsistency in database' | $T8 %]</h1>
cem DONE dbupgrade/taxkey_update.html:<h1>[% 'taxkey 0 is already allocated.' | $T8 %]</h1>
cem DONE dbupgrade/warehouse_form.html:<h1>[% 'Warehouse Migration' | $T8 %]</h1>
cem DONE delivery_order/form.html:<h1>[% FORM.title %] <span id='nr_in_title'>[%- SELF.order.number -%]</span></h1>
niklas DONE generic/calculate_qty.html:<!-- <h1>[% #title %]</h1> --><!-- PENDENT: wieso wurde das entfernt? Braucht es hier keinen Titel? -->
cem DONE gl/search.html:<h1>[% 'Journal' | $T8 %]</h1>
cem DONE ic/confirm_price_update.html:<h1>[% 'Update Prices' | $T8 %]</h1>
cem DONE ic/search_update_prices.html:<h1>[% 'Update prices' | $T8 %]</h1>
cem DONE letter/load_drafts.html:<h1>[% 'Load letter draft' | $T8 %]</h1>
cem *    login_screen/user_login.html:<h1>[% LxERP.t8('kivitendo v#1', version) %]</h1>
cem WIP  oe/edit_periodic_invoices_config.html:  <h1>[% title %]</h1>
cem DONE order/form.html:<h1>[% FORM.title %] <span id='nr_in_title'>[% SELF.order.number %]</span></h1>
niklas DONE part/form.html:<h1>[% FORM.title %] [% IF SELF.part.id %]: [% HTML.escape(SELF.part.displayable_name) %][% END %]</h1>
niklas DONE rc/step1.html:<h1>[% 'Reconciliation' | $T8 %]</h1>
niklas DONE rc/step2.html:<h1>[% accno | html %]--[% account | html %]</h1>
cem DONE reclamation/form.html:<h1>[% FORM.title %] <span id='nr_in_title'>[%- SELF.reclamation.record_number -%]</span></h1>
niklas DONE reconciliation/search.html:<h1>[% 'Reconciliation with bank' | $T8 %]</h1>
niklas DONE report_generator/chart_report.html:<h1>[% TITLE %]</h1>
niklas DONE report_generator/html_report.html:<h1>[% TITLE %]</h1>
niklas DONE rp/html_report_susa.html:<h1>[% 'Summen- und Saldenliste' | $T8 %] [% template_fromto %]</h1>
niklas ist toter Code (separater PR entfernt dies) rp/tax_report.html:<h1>[% title %] [% SET tax_report__accno_title = accno _ '_description' %][% GET $tax_report__accno_title %]</h1>
niklas DONE sepa/bank_transfer_edit.html:<h1>[% title %]: [% HTML.escape(export.ids.join(', ')) %]</h1>
niklas DONE shop_order/list.html:<h1>[% title %] &nbsp; <small>[% 'Number of data sets' | $T8 %]: [% SHOPORDERS.size %]</small></h1>
niklas DONE todo/show_todo_list.html:<h1>[% 'Your TODO list' | $T8 %]</h1>
niklas DONE ustva/config_step1.html:<h1>[% 'Tax Office Preferences' | $T8 %]</h1>
niklas DONE ustva/config_step2.html:<h1>[% 'Tax Office Preferences' | $T8 %]</h1>
niklas DONE wh/journal_filter.html:<h1>[% 'Report about warehouse transactions' | $T8 %]</h1>
niklas DONE wh/report_filter.html:<h1>[% 'Report about warehouse contents' | $T8 %]</h1>

Schwung 2 (evtl. durch Rebase dazu gekommen):
niklas DONE templates/design40_webpages/dbupgrade/default_bin_parts.html:<h1>[% '<b>Default Bins Migration !READ CAREFULLY!</b>' | $T8 %]</h1>
niklas DONE templates/design40_webpages/dbupgrade/erzeugnisnummern.html:<h1>[% 'Double partnumbers' | $T8 %]</h1>
niklas DONE templates/design40_webpages/letter/load_drafts.html:<h1>[% 'Load letter draft' | $T8 %]</h1>
niklas DONE templates/design40_webpages/oe/edit_periodic_invoices_config.html:  <h1>[% title %]</h1>
```

\* Separates Layout, kann so bestehen bleiben
