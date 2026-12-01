[comment]: <> (SPDX-License-Identifier: AGPL-3.0)

[comment]: <> (------------------------------------------------------)
[comment]: <> (Copyright © 2024, 2025, 2026  Pellegrino Prevete)
[comment]: <> (All rights reserved)
[comment]: <> (------------------------------------------------------)

[comment]: <> (This program is free software: you can redistribute)
[comment]: <> (it and/or modify it under the terms of the GNU Affero)
[comment]: <> (General Public License as published by the Free)
[comment]: <> (Software Foundation, either version 3 of the License.)

[comment]: <> (This program is distributed in the hope that it will be)
[comment]: <> (useful, but WITHOUT ANY WARRANTY; without even the)
[comment]: <> (implied warranty of MERCHANTABILITY or FITNESS FOR)
[comment]: <> (A PARTICULAR PURPOSE. See the)
[comment]: <> (See the GNU Affero General Public License for)
[comment]: <> (more details.)

[comment]: <> (You should have received a copy of the GNU Affero)
[comment]: <> (General Public License along with this program.)
[comment]: <> (If not, see <https://www.gnu.org/licenses/>.)

# Is it true that on Android any installed closed source application can make your device part of a botnet without any user prompt?

**Note:** This Q&A has been initially posted on the Unix & Linux
Stack Exchange, there a moderator ordered to re-open this on
the Android Stack Exchange and the Q&A got flagged for
cross-posting. Stack Exchange is just insane, is like a
school in which all the stuff, from the janitor to the
teacher, are allowed to close users into cabinets
like bullies in cartoons.

## Original question on Unix Stack Exchange

If all Android applications without any user prompt are still able after
Android 13 to
[auto-enable the equivalent of their own `systemd` user services at runtime](
  https://unix.stackexchange.com/questions/807521/is-it-correct-to-say-that-up-to-android-13-all-applications-could-get-enabled-th)
and they dont have to ask for confirmation to access the internet,
can't any closed source application potentially become at any time
a botnet client?

## Re-posted question on Android Stack Exchange

If all Android applications without any user prompt are still able
after Android 13 to auto-enable the equivalent of their own systemd
user services at runtime and they dont have to ask for confirmation
to access the internet, can't any closed source application potentially
become at any time a botnet client, meaning as a botnet a software
which can auto-start and give computing resource to a shared computer
the user does not control?

As a follow up to this question in case the answer was yes, I would
like to open another be shown both code to create a botnet without
any user prompt and to properly block an application to attach
the device to a botnet not even if the application tried really hard.

## Answer

Yes, Android allows developers to bootstrap botnets on users' devices
without needing any permission.

A stupid mitigation for this issue is to install a firewall and have
the application installed as a work application so it doesn't
have access to any data on the device, then kill its process it as soon
as it auto-start.

The above mitigation is stupid because a closed source application
is free to use any of the Linux vulnerabilities which have been found
these years and get root access in the timeframe from when it auto-start
to when you kill the process.

The only serious mitigation is to block internet access and deny
auto-start at system level. For the first one needs root access,
for the second one needs the custom `BOOT_COMPLETED` permission
set up by LineageOS or a
[program able to insert that permission into an existing Android system](
  deny-android-apps-auto-start.md).

Unfortunately for some unknown reason what you read above
can't be written on Stack Exchange or Stack Overflow.

We got this verbose answer from Morrison Chang, a moderator,
which obviously can't just say *yes, android is a malware*.
The answer includes an overview of how Google has had to slowly making
Android less of a malware because of national security.
Just in case, no, I doubt it's TMSC founder and yes,
also his answer got deleted together with my question.

Also I'd like to highlight it's not possible to edit nor to comment
to this answer on Stack Exchange and probably the only people
who can read it are me, Morrison and other moderators.

Obvious comments to the answer below are
*Android is a Linux system* and it can be made to
[behave same as a Linux system](
  https://github.com/themartiancompany/dogeos).

I won't comment to the Android developer Reddit
post because that person surely is curious,
because why on earth an application should be
able to open another application without having
been given the permissions to do so?

### Answer from Morrison Chang

**TLDR:**

Open source or closed source doesn't really matter. Third-party apps are
generally stoppable which should halt all activity owned by that app.
Apps can be restarted if the user interacts with the app in some way
(for example launching), but as documented in Android 15-Behavior
Changes it can get complicated even for app developers.
Of course uninstalling is the best path for malware apps,
as long as the user has not granted 'Device Owner' (MDM/EMM) permission
to such an app or its cohort.

**More detail**

Assuming stock modern AOSP, there is a strong incentive NOT to have
long running background services by third-party apps on device.

Over the life of Android, a number of malware/botnet vectors have
been restricted, see:
https://developer.android.com/guide/topics/permissions/default-handlers

and in Android 15 the 'Force Stop' behavior on apps has been clarified:
https://developer.android.com/about/versions/15/behavior-changes-all#enhanced-stop-states

Do realize that Android is not the same as a Linux system so saying
"equivalent to systemd user service" may be implying more functionality
than the Android system provides to Android third-party apps.

Starting with the fact that internet access for apps,
also known as `android.permission.INTERNET` property,
has no authorization prompt.

The rational for this has been provided by a post by the Android Engineering Team on Reddit:

> Regarding internet access, when we were originally designing runtime permissions
> we had a lot of discussion about whether this should be one. We ultimately came
> down clearly not, for two reasons: (1) it would greatly increase the number of
> permission requests users see, making them more likely to blindly say yes to all
> requests, and (2) disallowing internet access doesn’t actually do what people
> (the relatively few people who think they understand it) actually expect.
>
> Requests to be able to remove internet access are almost always really requests
> to “make sure this app can’t get any data off the device.” However, just removing
> this permission does not actually give that guarantee; there are numerous side-channels
> apps can use to still get data off the device. An obvious one is to launch the web browser
> with a URL for their web site, which has stashed in it a bunch of data they want to exfiltrate.
> And there are many others. It is really hard to actually give a guarantee that no data
> can be exfiltrated, while still giving enough capability for most apps to be functional.
>
> On top of that, if we were to give users the ability to turn off internet access,
> it is likely that we would also see numerous apps just not allowing themselves to be run without. It’s easy to justify needing internet access for your app to work. And for the apps that do allow themselves to work without internet access, this won’t protect most users, because they either won’t know what it means to say “no” at the runtime permission prompt, or they won’t know to go deep in to settings to turn off internet access.

The full Q&A worth a read. Source:
https://www.reddit.com/r/androiddev/comments/ci4tdq/comment/evq6qww/

Long running apps has been an issue with regards to battery usage so Doze mode was
introduced in in Android 6.0 to limit activity:

https://developer.android.com/training/monitoring-device-state/doze-standby

https://developer.android.com/training/monitoring-device-state/doze-standby#restrictions

Android 8.0 added more restrictions to process:

https://developer.android.com/about/versions/oreo/background#services

And Android developers need to do certain things to Android:
keep Service running when app is killed

Do realize that an app's behavior depends on user context so the features that exist
in a 'good app' may be the same as in a 'bad app'.

In addition to what Android's APIs enforces, device manufacturers have added on their own battery management software to restrict behavior even if the third-party app developer tries to conform to standards resulting in a site like: https://dontkillmyapp.com/

Android 15 brought additional changes:

https://developer.android.com/about/versions/15/behavior-changes-all#widgets-force-stop

https://developer.android.com/about/versions/15/behavior-changes-all#enhanced-stop-states

## License

These Q&A is released by Pellegrino Prevete under the terms
of the GNU Affero General Public License version 3.
