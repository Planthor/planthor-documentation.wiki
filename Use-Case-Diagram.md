# Use Case Diagram

![PlanUML](https://www.plantuml.com/plantuml/png/RP91Jy8m5CVl_HHFJdfOF7Wr1cA2ahXaKP5uBEovDNHzIrTSYFhTtMkbsR0dwE__UwNqttddf7M7HeiBLsE38Fik8ojDXKBZXmD7O5LLEoYLnPrJP8IGEqSMrXrQa9t_58B3OKeZp0ejZQi7OuDRMBJj3Bu4mEMRmXuUgK4eP8LNFCg82GDMNbHbG1cVyVULOVgC3JPRjD24gTCw7yz0hrmDIxd3BT5-jCDcu2VC_f9iHGwETB3GogxhoPPU3y7xm8i_p7ekZQmGyYCyaDITDmFBZvx4lpPHc8o4UulInLsy4L1mM5ctvRd2A2hX8kXpgWGKbN2I0gdL2A_KmitrGkjmBhwa9M8PpnSqdwqC9xp1azeZX2Gnnkd_iHyX_6F8ihjJRN4zAYj4SFkTPQbkuiZuLKIQg2TcPuLCLk7dOXtfUDn5Aez5fFDf2_5KwJkESVekvsZAGwD_0G00)

```plantuml
@startuml
left to right direction

actor User as User

rectangle "Planthor Web App" {
  (View Home Page) as ViewHomePage
  (Sign in) as SignIn
  (Remember me) as RememberMe
  (Sign in with Facebook) as SignInWithFacebook
  (Forgot your password) as ForgotYourPassword
  (Manage My Goals) as ManageMyGoals
  (View My Goals) as ViewMyGoals
  (Create My Goal) as CreateMyGoal
  (Update My Goal) as UpdateMyGoal
  (Remove My Goal) as RemoveMyGoal
  (View People Top 3/All Goals in Feed) as ViewPeopleGoalsInFeed
  (Like People Goals in Feed) as LikePeopleGoalsInFeed
}

User --> SignIn
User --> RememberMe
SignIn <|-- SignInWithFacebook
User --> ViewHomePage
User --> ForgotYourPassword
User --> ManageMyGoals
ManageMyGoals <|-- ViewMyGoals
ManageMyGoals <|-- CreateMyGoal
ManageMyGoals <|-- UpdateMyGoal
ManageMyGoals <|-- RemoveMyGoal
User --> ViewPeopleGoalsInFeed
User --> LikePeopleGoalsInFeed

@enduml
```
