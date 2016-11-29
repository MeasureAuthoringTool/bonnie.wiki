The fixture export tool will create test-ready fixtures from an extant database.  Before using this tool, make sure to load a copy of the desired database and set the database property in config/mongoid.yml

The fixture export task can be run from the command line as follows:

    bundle exec rake HDS:test:generate_fixtures

This command takes the following arguments:

    gen_test: boolean, if set to true the generated files will be placed in the appropriate test fixture directories.  If set to false files will be exported to a single folder.  Due to the way that bonnie's test helper suit imports fixtures, a fixture must be placed in a directory whose first path element after test/fixtures has the same name as the mongoDB collection the fixture will be loaded to.
    use_hqmf: In cases where the cms_id is CMSv0, cms_id is unsuitable for identifying the measure.  Set this flag to true in order to export using hqmf_id instead of cms_id
    user_email: the email of the user to be exported
    cms_id: id of the measure to be exported
    patient_first_name: first name of record to be exported
    patient_last_name: last name of the record to be exported.
    test_set: what component is the test being created for.  Will place fixture directories under the appropriate category.
    test_name: Allows you to define the name of the directories that will contain the fixture files.  If left blank, name will be generated from user_email, cms_id and first/last name.

Ex:

    bundle exec rake HDS:test:generate_fixtures[true,false,example@user.com,fake_cms,fake_first,fake_last,qrda]
    bundle exec rake HDS:test:generate_fixtures[true,false,example@user.com,fake_cms,fake_first,fake_last,qrda,fake_test]