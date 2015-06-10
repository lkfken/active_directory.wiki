A sample script on showing how to use [active_directory](https://github.com/lkfken/active_directory)

    require 'dotenv'
    Dotenv.load
    require 'yaml'
    require 'active_directory'
    require 'pp'
    
    settings = YAML::load_file('./config/setting.yml')
    
    settings[:auth].merge!(
        {:username => [ENV['USERNAME'], '@', ENV['USERDNSDOMAIN']].join,
         :password => ENV['PASSWORD']})
    
    ActiveDirectory::Base.setup(settings)
    
    # is it connected/authenticated to AD?
    pp ActiveDirectory::Base.connected?
    
    # show the first record of information found on the given userprincipalname.
    pp ActiveDirectory::User.find(:first, :userprincipalname => 'kleung@*')

    # show all records found with first name started with 'ken'
    pp ActiveDirectory::User.find(:all, givenname: 'ken*').map { |r| r[:cn] }
