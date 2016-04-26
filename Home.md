# Build instructions

 - Go to Metasploit Jenkins, Log in
 - Go to the Payloads tab
 - run Payloads-Build-Windows-Artifacts if there are windows changes
 - run Payloads-Build-Gem
 - pause to test the resulting gem
 - run Payloads-Publish-Gem, checking the IS_RELEASE_BUILD box
 - Update metasploit-framework's Gemfile and Gemfile.lock for the new version