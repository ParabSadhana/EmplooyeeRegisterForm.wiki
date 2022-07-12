<!DOCTYPE html>    
<html>    
<head>    
<meta name="viewport" content="width=device-width" />    
<title>ENROLLMENT</title>    
<link href="http://maxcdn.bootstrapcdn.com/bootstrap/4.1.1/css/bootstrap.min.css" rel="stylesheet" id="bootstrap-css"/>    
<script type="text/javascript" src="http://maxcdn.bootstrapcdn.com/bootstrap/4.1.1/js/bootstrap.min.js"></script>    
<script type="text/javascript" src="http://cdnjs.cloudflare.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>    
<link href="../../Content/StyleSheet.css" rel="stylesheet" type="text/css" />   
<script type="text/javascript" src="~/Scripts/jquery-1.7.1.js"></script>  
<script type="text/javascript" src="~/Scripts/jquery.validate.min.js"></script>  
<script type="text/javascript" src="~/Scripts/jquery.validate.unobtrusive.min.js"></script>  
<script type="text/javascript" src="~/Scripts/passwordscheck.js"></script>  
<link href="~/Scripts/passwordscheck.css" rel="stylesheet" />  
<script src="http://ajax.googleapis.com/ajax/libs/jquery/1.7.1/jquery.min.js"></script>  
</head>    
<body>       
<div class="container register">    
                <div class="row">    
                    <div class="col-md-3 register-left">    
                        <h3>Welcome</h3>    
                        
                     </div>    
                    <div class="col-md-9 register-right">    
                        <ul class="nav nav-tabs nav-justified" id="myTab" role="tablist">    
                            <li class="nav-item">    
                                <a class="nav-link active" id="home-tab" data-toggle="tab" href="../Enrollment/Index" role="tab" aria-controls="home" aria-selected="true">Register</a>    
                            </li>    
                            <li class="nav-item">    
                                <a class="nav-link" id="profile-tab" data-toggle="tab" href="../UserLogin/Index" role="tab" aria-controls="profile" aria-selected="false">Login</a>    
                            </li>    
                        </ul>    
						
                        <div class="tab-content" id="myTabContent">    
                            <div class="tab-pane fade show active" id="home" role="tabpanel" aria-labelledby="home-tab">    
                                <h3 class="register-heading">Apply as a Employee</h3>  
								
                                <div class="row register-form">    
                                    <div class="col-md-6">    
                                        <div class="form-group">    
                                         <label>Fisrt Name</label>
                                         <input type="text" name="first name" id="first" placeholder="first name" required>
                                        </div>    
										
                                          <div class="col-md-6">    
                                        <div class="form-group">    
                                         <labelLast Name</label>
                                         <input type="text" name="first name" id="last" placeholder="last name" required>
                                        </div>   
										
                                         <div class="col-md-6">    
                                        <div class="form-group">    
                                         <label>Date of Birth</label>
                                         <input typr="date" id="txtdate" />
                                        </div>  
										
                                        <div class="col-md-6">    
                                        <div class="form-group">    
                                         <label>Password</label>
                                         <input type="password" placeholder="Password" id="password" required>
                                        </div>

									  <div class="col-md-6">    
                                        <div class="form-group">    
                                         <label>Confirm Password</label>
                                         <input type="password" placeholder="Confirm Password" id="con_password" required>
                                        </div>   
                           
                                        <input type="submit" class="btnRegister"  value="Register"/>    
                                        <input type="submit" class="btnReset"  value="Reset"/>    
                                    </div>    
                                </div>    
                            </div>    
                         </div>    
                    </div>    
                </div>    
                   
      
   </body>    
</html>  