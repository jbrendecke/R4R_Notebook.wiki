## FOSS Update
Nothing new was learned in FOSS this week, we just went over capstones which be talked about below.

## Capstone Update
I continued updating the website. Still not too far along but definitely made some progress from last week. The biggest problem I had last week was that my website was live with my specific user name/repository URL, however, when I loaded the site, only text came up without format and pictures, also links to other pages didn't work. The error came from the baseurl line in _config.yaml ; I wrote the whole URL and just needed to write the /[repo_name]. 

Other struggles came from editing profiles under the team page. To have everyone show up, in team/index.md, {% include list.html data="members" component="portrait" filters="role: advisor" %}, will decide who's profile to display and in what order. Every role based on the team members must be listed after a "filters" to have them show up.

I still need to upload more photos and edit other pages but so far I think I have a decent idea of how to edit things. 