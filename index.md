<!-- Graduate Course on Trustworthy and Responsible AI (CENG7880 - METU Dept. of Computer Eng.)-->

<style>
.aS {
  display: block;
  list-style-type: disc;
  margin-left: 15px;
  margin-right: 15px;
  float: left;
  
}

.divS{
  display: block;
  list-style-type: disc;
  overflow: auto;
  padding-left: 60px;
  padding-right: 60px;
  margin:auto;
}

/* By Dominik Biedebach @domobch */

/* NAVIGATION */
nav {
  width: 100%;
  margin: 0 auto;
  padding: auto;
}

/* By Dominik Biedebach @domobch */
nav ul {
  list-style: none;
  text-align: center;
}
nav ul li {
  display: inline-block;
}
nav ul li a {
  display: block;
  padding: 1px;
  text-decoration: none;
  color: #5d5d5d;
  font-weight: 800;
  text-transform: uppercase;
  margin: 1px 1px;
  margin-top: 15px;
}
nav ul li a,
nav ul li a:after,
nav ul li a:before {
  transition: all .5s;
}
nav ul li a:hover {
  color: #555;
}

/* By Dominik Biedebach @domobch */


/* stroke */
nav.stroke ul li a,
nav.fill ul li a {
  position: relative;
}
nav.stroke ul li a:after,
nav.fill ul li a:after {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  margin: auto;
  width: 0%;
  content: '.';
  color: transparent;
  background: #333;
  height: 1px;
}
nav.stroke ul li a:hover:after {
  width: 100%;
}

nav.fill ul li a {
  transition: all 2s;
}


}
</style>


  <nav class="stroke">
    <ul>
      <li><a class="aS" href="#about">About the Course</a></li>
      <li><a class="aS" href="#instructor">Instructor</a></li>
      <li><a class="aS" href="#announcements">Announcements</a></li>
      <li><a class="aS" href="#weeklycoverage">Weekly Coverage</a></li>
    </ul>
  </nav>


------

### <tag id="about">About the Course</tag>

Deep learning based methods and their uses in various AI applications are very rapidly transforming science and technology. Although there is a tremendous interest in such methods in various fields such as computer vision, pattern recognition, speech recognition, natural language processing, robotics etc., the computational mechanisms for trust and responsibility in AI are still unsolved problems. This course provides an opportunity to students to raise awareness about the social, ethical and policy implications of AI; to study and develop deep learning based methods that are robust, explainable and fair.

This is a graduate-level course taught (<a href="https://catalog.metu.edu.tr/course.php?prog=571&course_code=5717880">CENG7880</a>) at the <a href="https://ceng.metu.edu.tr">Dept. of Computer Engineering</a>, <a href="https://metu.edu.tr">METU</a>. 

#### Catalog Description

Ethical concepts and principles of trust and responsibility in AI; computational methods for dependability and robustness in AI; computational methods for explainability in AI; computational methods for bias and fairness in AI.

#### Background Requirements

* Background in deep learning: The students must have taken <a href="https://catalog.metu.edu.tr/course.php?prog=571&course_code=5710403">CENG403 (Introduction to Deep Learning)</a> or <a href="https://catalog.metu.edu.tr/course.php?prog=571&course_code=5710501">CENG501 (Deep Learning)</a>.
* Programming skills in Python.

### <tag id="instructor">Instructor</tag> 

Prof. Dr. Sinan Kalkan<br>
<a href="https://metu.edu.tr">METU</a> <a href="https://ceng.metu.edu.tr">Dept. of Computer Engineering</a> and <a href="https://romer.metu.edu.tr">METU Robotics and AI Center</a><br>
<a href="https://user.ceng.metu.edu.tr/~skalkan/">https://user.ceng.metu.edu.tr/~skalkan/</a>

#### Syllabus 

The syllabus for the course is available <a href="CENG7880_Fall2026_Syllabus.pdf">here</a>.

#### Course Schedule

* Mondays between 9:40-12:30 at BMB-5, starting on <strike>28 September</strike> 5 October.
  
<!-- <div style="padding: 15px; border-left: 5px solid #d9383a; background-color: #fdf2f2; color: #000; border-radius: 4px; margin: 20px 0;">
  <strong>⚠️ CAUTION:</strong> No lecture on 28 September owing to the METU Opening Ceremony.
</div>-->

### <tag id=announcements>Announcements</tag> 

* Please attend the first lecture (5 October) to be considered for registration to the course.


### <tag id=weeklycoverage>Weekly Coverage</tag> 

| Week  | Topics | Material | 
| ------------- | ------------- |  ------------- |
| Week 1 (28 Sept)  | No lecture owing to the opening ceremony | |
| Week 2 (5 Oct ) | Introduction to the course and the main concepts in trustworthy and responsible AI  | <a href="./slides/CENG7880_week2-compressed.pdf">slides</a> |
| Week 3 (12 Oct)  | Robustness to Label and Covariate Shifts  | <a href="./slides/CENG7880_week3.pdf">slides</a> |
| Week 4 (19 Oct)  | Robustness Evaluation Bounds, Adversarial Robustness  | <a href="./slides/CENG7880_week4.pdf">slides</a> |
| Week 5 (26 Oct)  | Robustness: Adversarial Defenses, Verifying Robustness. Uncertainty: Calibration, Conformal Prediction.  | <a href="./slides/CENG7880_week5.pdf">slides</a> |
| Week 6 (2 Nov)  | Robustness: Predictive Uncertainty Types and their Quantification.   | <a href="./slides/CENG7880_week6.pdf">slides</a> |
| Week 7 (9 Nov)  | Robustness in LLMs/VLMs. Explainability: Introduction.   | <a href="./slides/CENG7880_week7.pdf">slides</a> |
| Week 8 (16 Nov)  | Explainability: Feature Attribution Methods [LIME].   | <a href="./slides/CENG7880_week8.pdf">slides</a> |
| Week 9 (23 Nov)  | Explainability: Feature Attribution Methods [SHAP, gradient-based saliency, counterfactuals]. Evaluating Feature Attribution Methods.    | <a href="./slides/CENG7880_week9.pdf">slides</a> |
| Week 10 (30 Nov)  | Explainability: Concept Bottleneck Models (by <a href="https://user.ceng.metu.edu.tr/~emre/">Dr. Emre Akbas</a>). Representation-level Methods. Influence Functions. Data Models.  | <a href="./slides/CENG7880_week10_CBMs.pdf">CBMs</a>, <a href="./slides/CENG7880_week10.pdf">slides</a> |
| Week 11 (7 Dec)  | Explainability: in LLMs. Fairness: Notions and Definitions. | <a href="./slides/CENG7880_week11.pdf">slides</a> |
| Week 12 (14 Dec)  | Fairness: Continue with Definitions, Fairness Algorithms. | <a href="./slides/CENG7880_week11.pdf">slides</a> |


