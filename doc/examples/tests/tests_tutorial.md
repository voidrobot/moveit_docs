---
source: https://moveit.picknik.ai/main/doc/examples/tests/tests_tutorial.html
---

# 통합/단위 테스트[](<tests_tutorial.md#integration-unit-tests> "링크로 이동")

다양한 로봇에서 MoveIt의 변경 사항을 테스트하는 방법, 단위 테스트 및 통합 테스트 포함.

**참고:** _이것은 초안 튜토리얼이며, 미래에 확장될 예정입니다_

## 시작하기[](<tests_tutorial.md#getting-started> "링크로 이동")

아직 수행하지 않았다면, [Getting Started](<../../tutorials/getting_started/getting_started.md>)의 단계를 완료했는지 확인하세요.

## 통합 테스트[](<tests_tutorial.md#integration-test> "링크로 이동")

MoveIt에서 higher-level move_group 기능을 테스트하기 위한 Python 기반 통합 테스트가 제공됩니다. 실행 방법은 다음과 같습니다:
    
    
    rostest moveit_ros_planning_interface python_move_group.test
    

## 테스트용 로봇[](<tests_tutorial.md#test-robots> "링크로 이동")

**Panda**

[panda_moveit_config](<https://github.com/moveit/panda_moveit_config>) 패키지에서:
    
    
    roslaunch panda_moveit_config demo.launch
    

**Fanuc M-10iA**

[moveit_resources](<https://github.com/moveit/moveit_resources>) 패키지에서:
    
    
    roslaunch moveit_resources demo.launch
    

## 단위 테스트[](<tests_tutorial.md#unit-tests> "링크로 이동")

### 단위 테스트 작성하기[](<tests_tutorial.md#writing-unit-tests> "링크로 이동")

전체 테스트 파일, 인클루드 포함,은 [여기](<https://github.com/moveit/moveit2_tutorials/blob/main/doc/examples/tests>)에서 moveit_tutorials GitHub 프로젝트에서 확인할 수 있습니다.

MoveIt은 테스트 프레임워크로 Google Test를 사용합니다.

Google Test에는 두 가지 유형의 테스트 함수가 있습니다. 첫 번째는 _TEST_ 로, 단순히 코드 내부를 실행합니다. 두 가지 이름을 받습니다: 테스트 케이스 이름(또는 테스트 스위트), 동일한 구성 요소와 관련된 여러 테스트의 그룹이며, 테스트 이름. 코드가 예상대로 동작하는지 확인하기 위해 어설션을 추가할 수 있습니다. ASSERT는 실패 시 테스트를 중지하고, EXPECT는 계속 실행하지만 테스트는 여전히 실패로 처리됩니다.
    
    
    TEST(MyFirstTestCase, TestName)
    {
      int x = 0;
      x = 5 * 10 + 4;
    
      ASSERT_NE(x, 0); /* NE는 'not equal'을 의미합니다 */
      EXPECT_EQ(x, 54);
    }
    

테스트 픽스처는 여러 테스트에서 동일한 데이터를 반복 로드하므로 공통 설정 코드를 중복 작성할 필요가 없습니다. 테스트 픽스처를 만들려면 먼저 ::testing::Test에서 파생된 클래스를 만듭니다. 생성자 또는 SetUp을 사용하여 정보를 로드할 수 있습니다. 여기서 MoveIt의 테스트 유틸리티를 사용하여 로봇 모델을 로드해 보겠습니다.
    
    
    class MyTestFixture : public ::testing::Test
    {
      /* 클래스 내 모든 멤버는 보호될 수 있습니다:. */
    protected:
      void SetUp() override
      {
        robot_model_ = moveit::core::loadTestingRobotModel("panda");
      }
    
      /* 테스트에서 사용하는 리소스를 정리해야 하는 경우, TearDown()에서 수행할 수 있습니다. */
      void TearDown() override
      {
      }
    
      moveit::core::RobotModelConstPtr robot_model_;
    };
    

이 픽스처가 로드한 데이터를 사용하는 테스트를 만들려면 TEST_F를 사용합니다.
    
    
    TEST_F(MyTestFixture, InitOK)
    {
      ASSERT_EQ(robot_model_->getURDF()->getName(), "panda");
      ASSERT_EQ(robot_model_->getSRDF()->getName(), "panda");
    }
    

MoveIt은 또한 간단한 로봇을 링크 및 조인트 구조로 빌드하는 데 도움이 되는 RobotModelBuilder 클래스를 제공합니다. 특정 테스트에 필요한 구조를 가지도록 만들 수 있습니다. 한 분기가 있는 Y 모양의 로봇을 만들어 보겠습니다.
    
    
    TEST(MyFirstTestCase, SimpleYRobot)
    {
      moveit::core::RobotModelBuilder builder("one_robot", "base_link");
      builder.addChain("base_link->a", "continuous");
      builder.addChain("a->b->c", "fixed");
      builder.addChain("a->d", "fixed");
      builder.addChain("d->e", "continuous");
      builder.addVirtualJoint("odom", "base_link", "planar", "base_joint");
      builder.addGroup({}, { "base_joint" }, "base_joint");
      ASSERT_TRUE(builder.isValid());
      moveit::core::RobotModelConstPtr robot_model = builder.build();
    
      /* 링크 c가 링크 d와 강성 연결되어 있어야 함을 확인해 봅시다. */
      const moveit::core::LinkTransformMap transforms = robot_model->getLinkModel("c")->getAssociatedFixedTransforms();
      auto maybe_link_d = transforms.find(robot_model->getLinkModel("d"));
      ASSERT_NE(maybe_link_d, transforms.end());
    }
    
    int main(int argc, char** argv)
    {
      testing::InitGoogleTest(&argc, argv);
      return RUN_ALL_TESTS();
    }
    

### 단위 테스트 실행하기[](<tests_tutorial.md#running-unit-tests> "링크로 이동")

catkin-tools를 사용하여 전체 MoveIt catkin 워크스페이스에서 단위 테스트를 로컬에서 실행하려면:
    
    
    catkin run_tests -iv
    

단일 패키지에 대한 테스트만 실행하려면:
    
    
    catkin run_tests --no-deps --this -iv
    

테스트의 대부분의 로그/출력 결과를 무시하려면:
    
    
    catkin run_tests --no-status --summarize --no-deps --this
    

## 코드 커버리지[](<tests_tutorial.md#code-coverage> "링크로 이동")

테스트 커버리지는 테스트 스위트를 실행하는 동안 실행된 코드 라인을 측정합니다. 통계를 누적하고 HTML 커버리지 보고서를 생성하려면, 최적화 없이 코드를 빌드하고 특수한 `_coverage` 타겟을 실행합니다:
    
    
    sudo apt install ros-noetic-code-coverage
    catkin config --cmake-args -DENABLE_COVERAGE_TESTING=ON -DCMAKE_BUILD_TYPE=Debug
    catkin build
    catkin build moveit_core -v --no-deps --catkin-make-args moveit_core_coverage
    

출력은 커버리지 보고서의 위치를 표시하며, 다음 이미지와 유사하게 보입니다:

[![예제 코드 커버리지 출력](../../../_images/code_coverage_example.png) ](<../../../_images/code_coverage_example.png>)
