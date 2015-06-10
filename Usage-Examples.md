A sample script on showing how to use [active_directory](https://github.com/lkfken/active_directory)

    require 'dotenv'
    Dotenv.load
    require 'yaml'
    require 'active_directory'
    require 'pp'

    # setting.yml content
    # ---
    # :host: ad.example.com
    # :base: DC=example,DC=com
    # :port: 389
    # :auth:
    #   :method: :simple

    settings = YAML::load_file('./config/setting.yml')
    
    # add username and password to settings.
    settings[:auth].merge!(
        {:username => [ENV['USERNAME'], '@', ENV['USERDNSDOMAIN']].join,
         :password => ENV['PASSWORD']})
    
    # connecting to Active Directory
    ActiveDirectory::Base.setup(settings)
    
    # is it connected/authenticated to AD?
    pp ActiveDirectory::Base.connected?
    
    # show the first record of information found on the given userprincipalname.
    pp ActiveDirectory::User.find(:first, :userprincipalname => 'kleung@*')

    # show all records found with first name started with 'ken'
    pp ActiveDirectory::User.find(:all, givenname: 'ken*').map { |r| r[:cn] }
