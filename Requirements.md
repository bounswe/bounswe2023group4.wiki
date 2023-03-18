## Glossary
Will be discussed in further meetings

## Definitions

* Account: A set of platform related information with unique e-mail address.
* Guest: A person who didn't signed up to the system.
* Poll: A question with a limited number of answers shared with users to be answered.
* Profile: Number of information that user has allowed to be shared.
* Tag: Keywords used to categorize polls.
* User: A person who signed up to the system.

# Project Requirements
## 1. Functional Requirements
### 1.1 User Requirements

<details>
 <summary> 
  1.1.1 Guests
 </summary>
 <ul>
  <li> 1.1.1.1 Guests shall be able to see polls</li>
  <li> 1.1.1.2 Guests shall not be able to create polls</li>
  <li> 1.1.1.3 Guests shall not be able to vote in polls</li>
  <li> 1.1.1.4 Guests shall be able to see other user's profile</li>
  <li> 1.1.1.5 Guests shall be able to give feedbacks</li>
  <li> 1.1.1.6 Guests shall not be able to add friends</li>
 </ul> 
</details>

<details>
 <summary> 
  1.1.2 Authentication
 </summary>
 <ul>
  <li>
   1.1.2.1 Sign up
   <ul>
    <li>1.1.2.1.1 Users shall sign up by giving necessary information</li>
    <li>1.1.2.1.2 Users should be able to sign up with google</li>
   </ul> 
  </li>
<li>
   1.1.2.2 Sign in
   <ul>
    <li>1.1.2.2.1 Users shall sign in with their username/email and password</li>
    <li>1.1.2.2.2 Users should be able to sign in with google</li>
   </ul> 
  </li>
 </ul> 
</details>
<details>
 <summary> 
  1.1.3 Profile
 </summary>
<ul> 
<li>1.1.3.1 Users shall have a profile page which they can display their name, username, profile picture, bio, polls, achievements</li>
<li>1.1.3.2 Users shall have a profile page which includes the visible information about the user </li>
<li>1.1.3.3 Users shall have a option to hide their information except the username </li>
<li>1.1.3.4 Users shall have a option to decide which of their actions will be displayed in their profile</li>
</ul>
</details>
<details>
 <summary> 
  1.1.4 Users
 </summary>
<ul> 
<li>1.1.4.1 Users shall be able to post polls</li>
<li>1.1.4.2 Users shall be able to add friends</li>
<li>1.1.4.3 Users shall be able to share their achievements on their social media platforms</li>
<li>1.1.4.4 Users shall be able to share their polls on their social media platforms</li>
<li>1.1.4.5 Users shall be able to vote on polls</li>
</ul>
</details>

### 1.2 System Requirements
<details>
 <summary> 
  1.2.1 Polls 
 </summary>
<ul> 
<li>1.2.1.1 Polls shall have a title, at least two options </li>
<li>1.2.1.2 Polls shall have tags by category </li>
<li>1.2.1.3 Polls shall have filterable tags </li>
<li>1.2.1.4 Polls shall have share feature</li>
</ul>
</details>

## 2. Non-Functional Requirements 
### 2.1 Portability and Compatibility Requirements
 <ul>
  <li> 2.1.1 The website shall be able to run on Google Chrome, Yandex, Safari, Internet Explorer and Firefox without any extra work, any failure regarding its specified performance and scalability requirements and any change in its behavior.</li>
  <li> 2.1.2 The application shall be able to run on Android API 24 and later versions without any extra work and change in the behavior.</li>
  <li> 2.1.3 The application shall be able to run on iOS 16.0 and later versions without any extra work and change in the behavior.</li>
 </ul>

### 2.2 Performance and Scalability Requirements

 <ul>
  <li> 2.2.1 The website's page load time shall be maximum 6 seconds. </li>
  <li> 2.2.2 The website's page load time should be under 3 seconds on average. </li>
  <li> 2.2.3 The website should have an average response time between 0.1 - 1 second. </li>
 </ul>

### 2.3 Reliability, Maintainability, Availability Requirements

 _The Reliability, Maintainability, Availability requirements will be decided at the further stages of the project._

### 2.4 Security Requirements

 <ul>
  <li> 2.4.1 An unauthorized access to admin panel shall be blocked by defining different login flows and different user roles as user actions. </li>
  <li> 2.4.2 All nicknames shall be different from each other.</li>
  <li> 2.4.3 KVKK provisions shall be applied.  </li>
 </ul>

### 2.5 Localization Requirements

_These are localization requirements for Turkey. If our customer decides to enter other markets, suitable localization requirements will be applied._

 <ul>
  <li> 2.5.1 The language of the website shall be Turkish. </li>
  <li> 2.5.2 The date format shall be date.month.year.</li>
  <li> 2.5.3 The context of the website shall be proper to the regulations of Turkey. </li>
  <li> 2.5.4 The website shall be able to show Turkish characters without any problem. </li>
  <li> 2.5.5 The sorting algorithms(if any) used on the website shall be according to Turkish alphabet. </li>
 </ul>

### 2.6 Usability Requirements

_Adequately trained users are considered to be the appropriate users for testable usability requirements._

 <ul>
  <li> 2.6.1 Users should be adequately trained by aid of simple instructions when they are first sign-up to the website. </li>
  <li> 2.6.2 The appropriate user should be able to login to the system.</li>
  <li> 2.6.3 The appropriate user should be able to post a new poll. </li>
  <li> 2.6.4 The appropriate user should be able to predict on a poll. </li>
  <li> 2.6.5 The appropriate user should be able to personalize his/her profile. </li>
  <li> 2.6.6 Components in the page should have overlay description for special users. </li>
 </ul>




